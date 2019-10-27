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
})
```

# Async Await

```
const initProfile = {
  followers: null,
  publicRepos: null
}


const [profile, getProfile] = useState(initProfile)

async function getProfile() {
  const response = await fetch('url')
  const json = await response.json()

  setProfile({
    followers: json.followers,
    publicRepos: json.public_repos
  })
}
```

# usePrevious

```
function usePrevious(value) {
  const ref = useRef(null)

  useEffect(() => {
    ref.current = value
  })
}
```

# useLayoutEffect

```
function useDim(el, val) {
  useLayoutEffect(() => {
    let boundingBox = el.current.getBoundingClientRect()
    console.log(JSON.stringify.(boundingBox))
  }, [val])
}
```






