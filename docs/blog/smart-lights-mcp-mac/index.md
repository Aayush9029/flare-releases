# How to control smart lights and Mac volume in one chat

Flare can change Mac volume directly. Connect a compatible MCP server to control a lamp or thermostat from the same reply.

[Flare](https://aayush9029.github.io/flare-releases/blog/smart-lights-mcp-mac/) · Aayush Pokharel · 2026-12-13

Start with “Set my Mac volume to 35%.” Check the request, then drag the slider or click the speaker to mute and unmute. That’s a built-in Mac control. A lamp needs a connection to the service that knows about your lights.

## Connect a home control service

1. Open Flare’s **Settings → Tools**. Choose **iMCP** if you already use its paired home helper, or **Add Server…** for another compatible service.
2. Choose **Save & Connect**. Finish pairing or granting access in the other app if requested.
3. Expand the connection. Look for a tool that reads your devices and one that can set brightness.

Only enable a server you trust. **Every Flare agent can call an enabled server’s tools**, including tools that change or delete data. You can turn the connection off in Settings.

## How do I know the slider controls the right lamp?

> Read my living room lights. Show a brightness slider for each selection. Use each light’s device ID when I make a change. Put my Mac’s volume beside the lights.

![A living room lighting control with the Sofa lamp selected and brightness at 75 percent](https://aayush9029.github.io/flare-releases/media/guides/living-room-light-brightness.webp)

Select **Sofa** and move the slider a little. A connected control sends the new level when you release it. Ask for a fresh reading from the service and compare it with the lamp. A slider made from sample data can move entirely inside the chat.

## Can I change the temperature too?

![A living room thermostat set to 20 degrees with minus and plus buttons](https://aayush9029.github.io/flare-releases/media/guides/thermostat-temperature-controls.webp)

If the server can set the target temperature, ask for that control with the room name and units. Check whether the reading is the current temperature or the target before you adjust it.
