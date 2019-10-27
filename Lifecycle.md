# useEffect

```
const [time, setTime] = useState(Date)

useEffect(() => {
  let hendle = setInterval(() => {
    setTime(Data)
  }, 1000)

  return () => {
    clearInterval(handle)
  }
})
```

```
const [xy, setXY] = useState(initXY)

function mousemoveHandle(event) {
  setXY({
    x: event.clientX,
    y: event.clientY
  })
}

useEffect(() => {
  window.addEventLister("mousemove", mousemoveHandle)
  return () => {
    window.removeEventLister("mousemove", mousemoveHandle)
  }
}
```