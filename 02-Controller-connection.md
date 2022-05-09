## Controller not working - try this code 
- `sudo bluetoothctl`
- `agent on`
- `scan on`
- `scan off`
- `pair <MAC ADDRESS>`
- `trust <MAC ADDRESS>`
- `connect <MAC ADDRESS>`

## tips 
- <MAC ADDRESS> is shown as `Controller D8:61:62:B3:4D:2A`
- When the controller is registered, then start it from `connect <MAC Address>`
- Example : 
![image](https://user-images.githubusercontent.com/52179017/167446066-7d804962-d650-4dce-96e7-982e5e7bf626.png)

- In case, the bluetooth fails to connect wireless controller, then `remove <MAC Address>` and try again

## reference
https://www.clearpathrobotics.com/assets/guides/melodic/jackal/startup.html