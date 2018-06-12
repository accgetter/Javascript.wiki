```
/*
hyperapp export two functions.

1. "h" funcition.
node の情報をhashで返却する関数

2. "app" function.
action と state を結びつける関数（action内でstateを変更する処理）
action のfunction実行時のrenderの処理も定義
*/

// elementの情報をhashで返却するfunction
/*
      {
        nodeName: name,                     // exp: div, input etc
        attributes: attributes || {},       // exp: className, onclick
        children: children,                 // same format object or plane string
        key: attributes && attributes.key   // key string or integer
      }
*/
export function h(name, attributes) {
  var rest = []                 // name のchildrenとなるもの
  var children = []
  var length = arguments.length // 引数の数

  // 1. 引数が3つ以上の場合は3つ目の引数(childrenになるもの)をrestに格納
  while (length-- > 2) rest.push(arguments[length])

  // 2. children を抽出
  while (rest.length) {
    // restの最後尾の値(child)をnodeに代入
    var node = rest.pop() // ここでpopするので無限ループにならない
    // node がnull以外かつ、1個以上値を持つ配列の場合でnodeの中身を取り出しrestに追加
    if (node && node.pop) {
      for (length = node.length; length--; ) {
        rest.push(node[length]) // roopを続けるためにpushする
      }

    // node がnull以外かつ、boolean以外の値の場合childrenに追加
    } else if (node != null && node !== true && node !== false) {
      children.push(node)
    }
  }

  // name がfunctionの場合はh関数を想定している(h関数の入れ子)
  return typeof name === "function"
    ? name(attributes || {}, children) // 再帰
    : {
        nodeName: name,
        attributes: attributes || {},
        children: children,
        key: attributes && attributes.key
      }
}

export function app(state, actions, view, container) {
  var map = [].map // native code function
  var rootElement = (container && container.children[0]) || null
  var oldNode = rootElement && recycleElement(rootElement)
  var lifecycle = []
  var skipRender // render処理を二重で走らせない為のフラグ
  var isRecycling = true
  var globalState = clone(state) // stateをshallow copy
  var wiredActions = wireStateToActions([], globalState, clone(actions))

  scheduleRender()

  return wiredActions

  // shallow copy hash
  function recycleElement(element) {
    return {
      nodeName: element.nodeName.toLowerCase(),
      attributes: {},
      children: map.call(element.childNodes, function(element) {
        return element.nodeType === 3 // Node.TEXT_NODE
          ? element.nodeValue
          : recycleElement(element)
      })
    }
  }

  // hashを返す
  function resolveNode(node) {
    return typeof node === "function" // h関数を想定している
      ? resolveNode(node(globalState, wiredActions))
      : node != null
        ? node
        : ""
  }

  function render() {
    skipRender = !skipRender

    var node = resolveNode(view)

    if (container && !skipRender) {
      // rootElement -> containerの0番目(直下)のelement
      // oldNode -> view をrecycleElementでshallow copyしたhash
      // node -> hash
      rootElement = patch(container, rootElement, oldNode, (oldNode = node))
    }

    isRecycling = false

    while (lifecycle.length) lifecycle.pop()()
  }

  function scheduleRender() {
    if (!skipRender) {
      skipRender = true
      setTimeout(render)
    }
  }

  // shallow copy
  // hashの場合は参照されるので、copy元、copy先をどちらを変更してもshallow copyとなる
  // 第一階層ののhashそのものを上書きするとdeep copy となり新たなmemory領域を使用する
  function clone(target, source) {
    var out = {}

    for (var i in target) out[i] = target[i]
    for (var i in source) out[i] = source[i]

    return out
  }

  function setPartialState(path, value, source) {
    var target = {}
    if (path.length) {
      // 先頭の値をkeyにしてpathが2つ以上の場合は、再帰処理(2つ以上のケースってあるのか？)
      target[path[0]] =
        path.length > 1
          ? setPartialState(path.slice(1), value, source[path[0]])
          : value
      // global state を部分的に更新して返却
      return clone(source, target)
    }
    return value
  }

  function getPartialState(path, source) {
    var i = 0
    while (i < path.length) {
      source = source[path[i++]]
    }
    return source
  }

  // actoin が stateを更新できるようにする
  // action内にstateと同じkeyを持つことで 当該partial stateを更新できる
  /*
    const state = {
      counter: {
        count: 0
      }
    }
    
    const actions = {
      counter: {
        down: value => state => ({ count: state.count - value }),
        up: value => state => ({ count: state.count + value })
      }
    }
  */
  function wireStateToActions(path, state, actions) {
    for (var key in actions) {
      typeof actions[key] === "function"
        ? (function(key, action) {
            // function で wrap して返却
            actions[key] = function(data) {

              // function の入れ子の場合、実行してfunctionを取り出す
              var result = action(data)

              if (typeof result === "function") {
                // function の入れ子の場合、実行してfunctionを取り出し実行する
                result = result(getPartialState(path, globalState), actions)
              }

              if (
                result &&
                result !== (state = getPartialState(path, globalState)) &&
                !result.then // !isPromise
              ) {
                // なぜ引数の中でsetPartialStateしているのか？
                scheduleRender(
                  (globalState = setPartialState(
                    path,
                    clone(state, result),
                    globalState
                  ))
                )
              }

              return result
            }
          })(key, actions[key])
        // functionじゃない場合、stateにkeyを追加し,actionを上書きして再帰処理している
        // actionを上書きする方法は、key, もしくは valueをあらたにkeyにhashをもたせて返却
        : wireStateToActions(
            path.concat(key),
            (state[key] = clone(state[key])),    // 右側のcloneした値を引数として渡す
            (actions[key] = clone(actions[key])) // 右側のcloneした値を引数として渡す
          )
    }

    return actions
  }

  function getKey(node) {
    return node ? node.key : null
  }

  function eventListener(event) {
    return event.currentTarget.events[event.type](event)
  }

  function updateAttribute(element, name, value, oldValue, isSvg) {
    // key の場合はスキップ
    if (name === "key") {
    } else if (name === "style") {
      for (var i in clone(oldValue, value)) {
        var style = value == null || value[i] == null ? "" : value[i]
        if (i[0] === "-") {
          element[name].setProperty(i, style)
        } else {
          element[name][i] = style
        }
      }
    } else {
      // onから始まる場合、event listener 
      if (name[0] === "o" && name[1] === "n") {
        name = name.slice(2) // on を除去

        // event 定義が存在した場合oldValueに格納
        if (element.events) {
          if (!oldValue) oldValue = element.events[name]
        } else {
          element.events = {}
        }

        element.events[name] = value

        if (value) {
          if (!oldValue) {
            element.addEventListener(name, eventListener)
          }
        } else {
          element.removeEventListener(name, eventListener)
        }
      // "in" is check exist key in Object
      } else if (name in element && name !== "list" && !isSvg) {
        element[name] = value == null ? "" : value
      } else if (value != null && value !== false) {
        element.setAttribute(name, value)
      }

      if (value == null || value === false) {
        element.removeAttribute(name)
      }
    }
  }

  function createElement(node, isSvg) {
    var element =
      typeof node === "string" || typeof node === "number"
        ? document.createTextNode(node)
        : (isSvg = isSvg || node.nodeName === "svg")
          ? document.createElementNS(
              "http://www.w3.org/2000/svg",
              node.nodeName
            )
          : document.createElement(node.nodeName)

    var attributes = node.attributes
    if (attributes) {
      // oncreate がある場合 lifecycle にthunkとして追加
      if (attributes.oncreate) {
        lifecycle.push(function() {
          attributes.oncreate(element)
        })
      }

      // 再帰処理でchildを生成して追加
      for (var i = 0; i < node.children.length; i++) {
        element.appendChild(
          createElement(
            (node.children[i] = resolveNode(node.children[i])),
            isSvg
          )
        )
      }

      for (var name in attributes) {
        updateAttribute(element, name, attributes[name], null, isSvg)
      }
    }

    return element
  }

  function updateElement(element, oldAttributes, attributes, isSvg) {
    for (var name in clone(oldAttributes, attributes)) {
      if (
        attributes[name] !==
        (name === "value" || name === "checked"
          ? element[name]
          : oldAttributes[name])
      ) {
        updateAttribute(
          element,
          name,
          attributes[name],
          oldAttributes[name],
          isSvg
        )
      }
    }

    var cb = isRecycling ? attributes.oncreate : attributes.onupdate
    if (cb) {
      lifecycle.push(function() {
        cb(element, oldAttributes)
      })
    }
  }

  function removeChildren(element, node) {
    var attributes = node.attributes
    if (attributes) {
      for (var i = 0; i < node.children.length; i++) {
        removeChildren(element.childNodes[i], node.children[i])
      }

      if (attributes.ondestroy) {
        attributes.ondestroy(element)
      }
    }
    return element
  }

  function removeElement(parent, element, node) {
    function done() {
      parent.removeChild(removeChildren(element, node))
    }

    // onremove はstate変更でnodeがきえた場合に呼ばれる
    var cb = node.attributes && node.attributes.onremove
    if (cb) {
      cb(element, done)
    } else {
      done()
    }
  }

  function patch(parent, element, oldNode, node, isSvg) {
    // 変更がない場合(初期表示)そのままreturn
    if (node === oldNode) {
    // delete ? 
    } else if (oldNode == null || oldNode.nodeName !== node.nodeName) {
      var newElement = createElement(node, isSvg)
      parent.insertBefore(newElement, element)

      if (oldNode != null) {
        removeElement(parent, element, oldNode)
      }

      element = newElement
    } else if (oldNode.nodeName == null) {
      element.nodeValue = node

    // 2回目以降
    } else {
      // 次回ここから解析
      updateElement(
        element,
        oldNode.attributes,
        node.attributes,
        (isSvg = isSvg || node.nodeName === "svg")
      )

      var oldKeyed = {}
      var newKeyed = {}
      var oldElements = []
      var oldChildren = oldNode.children
      var children = node.children

      for (var i = 0; i < oldChildren.length; i++) {
        oldElements[i] = element.childNodes[i]

        var oldKey = getKey(oldChildren[i])
        if (oldKey != null) {
          oldKeyed[oldKey] = [oldElements[i], oldChildren[i]]
        }
      }

      var i = 0
      var k = 0

      while (k < children.length) {
        var oldKey = getKey(oldChildren[i])
        var newKey = getKey((children[k] = resolveNode(children[k])))

        if (newKeyed[oldKey]) {
          i++
          continue
        }

        if (newKey != null && newKey === getKey(oldChildren[i + 1])) {
          if (oldKey == null) {
            removeElement(element, oldElements[i], oldChildren[i])
          }
          i++
          continue
        }

        if (newKey == null || isRecycling) {
          if (oldKey == null) {
            patch(element, oldElements[i], oldChildren[i], children[k], isSvg)
            k++
          }
          i++
        } else {
          var keyedNode = oldKeyed[newKey] || []

          if (oldKey === newKey) {
            patch(element, keyedNode[0], keyedNode[1], children[k], isSvg)
            i++
          } else if (keyedNode[0]) {
            patch(
              element,
              element.insertBefore(keyedNode[0], oldElements[i]),
              keyedNode[1],
              children[k],
              isSvg
            )
          } else {
            patch(element, oldElements[i], null, children[k], isSvg)
          }

          newKeyed[newKey] = children[k]
          k++
        }
      }

      while (i < oldChildren.length) {
        if (getKey(oldChildren[i]) == null) {
          removeElement(element, oldElements[i], oldChildren[i])
        }
        i++
      }

      for (var i in oldKeyed) {
        if (!newKeyed[i]) {
          removeElement(element, oldKeyed[i][0], oldKeyed[i][1])
        }
      }
    }
    return element
  }
}
```
