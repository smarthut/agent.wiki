There is also a TCP version of API available. However, Laurent-112 doesn't support multiple connections via TCP, so this package contains only HTTP version.

Here is the code for accessing to Laurent112 via TCP

```go
// Package laurent112 provides Go API for MP716 Laurent 112 device
// more information: http://kernelchip.ru/Laurent-112.php
package laurent112

import (
    "bufio"
    "fmt"
    "log"
    "net"
    "net/http"
    "net/url"
    "strconv"
    "strings"
    "time"
)

const (
    okStatus  string = "#OK"
    errStatus string = "#ERR"
)

// Laurent112 contains data for Megad328 device
type Laurent112 struct {
    host, password  string
    url             url.URL
    client          http.Client    // HTTP connection
    UpdatedAt       time.Time      `json:"updated_at"`
    Sockets         [socketNum]int `json:"sockets"`
    conn            net.Conn
    DeviceName      string `json:"device_name,omitempty"`
    FirmwareVersion string `json:"firmware_version,omitempty"`
    SerialNumber    string `json:"serial_number,omitempty"`
}

// NewTCP creates new Laurent112 connection
func NewTCP(host string, password string) Laurent112 {
    conn, err := net.Dial("tcp", host)
    if err != nil {
        log.Fatal(err)
    }

    d := Laurent112{
        conn:     conn,
        host:     host,
        password: password,
    }
    d.requestInfo()
    d.checkSecurity()

    return d
}

// Request makes basic request to Laurent112 and returns response from
// Laurent112
func (d Laurent112) Request(cmd string) string {
    fmt.Fprint(d.conn, cmd+"\r\n")
    response, err := bufio.NewReader(d.conn).ReadString('\n')
    if err != nil {
        log.Fatal(err)
    }
    return strings.Replace(response, "\r\n", "", -1)
}

// Ping returns true if Laurent112 responds for $KE command
func (d Laurent112) Ping() bool {
    status := d.Request("$KE")
    return status == okStatus
}

// SetRelay sets status of relay (0 - off, 1 - on).
// Possible relay numbers 1 .. 12
func (d Laurent112) SetRelay(relNum int, val int) bool {
    status := d.Request(fmt.Sprintf("$KE,REL,%d,%d", relNum, val))
    return status != errStatus
}

// Relay returns status of relay (0 - off, 1 - on, -1 - error)
// Possible relay numbers 1 .. 12
func (d Laurent112) Relay(relNum int) int {
    status := d.Request(fmt.Sprintf("$KE,RDR,%d", relNum))
    if status != errStatus {
        statusArr := strings.Split(status, ",")
        relStatus, err := strconv.Atoi(statusArr[2])
        if err != nil {
            log.Fatal(err)
        }
        return relStatus
    }
    return -1
}

func (d *Laurent112) requestInfo() {
    status := d.Request(fmt.Sprintf("$KE,INF"))
    if status != errStatus {
        statusArr := strings.Split(status, ",")
        d.DeviceName = statusArr[1]
        d.FirmwareVersion = statusArr[2]
        d.SerialNumber = statusArr[2]
    }
}

func (d Laurent112) checkSecurity() {
    status := d.Request("$KE,SEC,GET")
    if status == "#Access denied. Password is needed." {
        status := d.Request(fmt.Sprintf("$KE,PSW,SET,%s", d.password))
        fmt.Println(status)
        if status != "#PSW,SET,OK" {
            log.Fatal("ERROR!")
        }
    }
}
```