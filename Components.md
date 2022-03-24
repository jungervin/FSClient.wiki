To create a panel I use [https://inkscape.org/](Inkscape) a free svg image editor



# ToggleButton

Create three images:
- off
- on
- touch

![](https://github.com/jungervin/FSClient/blob/main/doc/images/toggle_button.png)



![](https://github.com/jungervin/FSClient/blob/main/doc/images/toggle_button_group.png)
```js
var bat = new ToggleButton(svg, "bat_off", "bat_on", "bat_tap")
bat.onClicked = function (e) {
    SimVar.SetSimVarValue("K:TOGGLE_MASTER_BATTERY", 'number', 1)
}
bat.update = function () {
    this.setState(SimVar.GetSimVarValue("ELECTRICAL MASTER BATTERY:1", "bool"))
}
MQTTClient.elements.push(bat)
```