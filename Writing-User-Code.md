
### Executing command a certain duration after an event.

```go
func (m *Viki) modeSleep(in chan devicemanager.DeviceData) {

  log.Printf("starting user routine mode sleep handler...")

  for {
    select {
    // Channel to receive any events.
    case got := <-in:
       d, _ := got.Data.(string) // Assert data as string.
      // If the living room motion sensor triggers.
      if m.GetObjectName(got.Object) == "living_ms1" && d == "On" { 
        // Turn on the living room light.
        m.ExecObject("living light", "On")
        // After 10s turn off the light.
        time.AfterFunc(10*time.Second, func() {
          m.ExecObject("living light", "Off")
        })
      }
    }
  }
}
```

### Counting the number of certain types of events in a duration

```go
func (m *Viki) modeSleep(in chan devicemanager.DeviceData) {

  log.Printf("starting user routine mode sleep handler...")

  var (
    counting bool = false
    cnt      int  = 0
  )

  for {
    select {
    // Channel to receive any events.
    case got := <-in:
      d, _ := got.Data.(string)
      if m.GetObjectName(got.Object) == "living_ms1" && d == "On" {
        // Start the count.
        if !counting {
          counting = true
          // After specified duration stop the count.
          time.AfterFunc(20*time.Second, func() {
            counting = false
            log.Printf("got %d movements", cnt)
            // Take action here depending on value of count.
            cnt = 0
          })
        } else {
          cnt += 1
        }
      }
    }
  }
}
```
