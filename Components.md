# ToggleButton



```ruby
var bat = new ToggleButton(svg, "bat_off", "bat_on", "bat_tap")
bat.onClicked = function (e) {
    SimVar.SetSimVarValue("K:TOGGLE_MASTER_BATTERY", 'number', 1)
}
bat.update = function () {
    this.setState(SimVar.GetSimVarValue("ELECTRICAL MASTER BATTERY:1", "bool"))
}
MQTTClient.elements.push(bat)
```