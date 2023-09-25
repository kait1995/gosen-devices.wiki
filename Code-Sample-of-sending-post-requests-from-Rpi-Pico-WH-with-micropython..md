```
import network
import socket
from time import sleep
import machine
import ujson
import urequests as requests

ssid = 'SSID'
password = 'PASSWORD'

def connect():
    #Connect to WLAN
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(ssid, password)
    while wlan.isconnected() == False:
        print('Waiting for connection...')
        sleep(1)
    ip = wlan.ifconfig()[0]
    print(f'Connected on {ip}')
    return ip

try:
    ip = connect()
    
    # Set an ip address of your host server that runs spring boot application
    # (e.g., "http://xxx.xxx.xxx.xxx:8080/v1/system/add").
    url = "http://{Host ip address here}:8080/v1/system/add"
    headers = {"Content-Type": "application/json"}
    payload = ujson.dumps({
        'title':'Title',
        'deviceNumber':12345,
        'isActivated':False,
        'useCamera':True,
        'useTimer':True,
        'timerStart':"Timer start",
        'timerEnd':"Timer end",
        'manualWatering':True,
        'status0':True,
        'status1':True,
        'status2':True,
        'status3':True,
        'status4':True,
        'status5':True,
        'status6':True,
        'status7':True,
        'status8':True,
        'status9':True
    })
    response = requests.post(url, headers = headers, data = payload)
    content = response.headers
    print(content)
    response.close()


except KeyboardInterrupt:
    machine.reset()

```