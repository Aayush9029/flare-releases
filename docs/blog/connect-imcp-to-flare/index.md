# How to connect iMCP to Flare and test it on Mac

Connect iMCP to Flare, test the connection with a system sound, and check which Calendar tools your Mac makes available before letting an agent use them.

[Flare](https://aayush9029.github.io/flare-releases/blog/connect-imcp-to-flare/) · Aayush Pokharel · 2026-12-13

Install [iMCP](https://github.com/mattt/iMCP) in Applications, turn on its server, then choose **Settings → Tools → iMCP** in Flare. Click **Save & Connect** and approve the connection if iMCP asks. You can test it with a system sound before sharing a calendar or contact list.

## Decide what Flare can do

Open iMCP’s menu bar icon. Check which services are on and switch off any you won’t use. In iMCP’s settings, select a service to review its tools. For a read-only Calendar connection, turn off **Allow tools that make changes** for Calendar.

**Every Flare agent can use an enabled server’s tools.** Calls from chat, voice, or a widget can change or delete records without a separate Flare review. The server and macOS can still ask for permission. Your selected model can receive ordinary tool results.

## Test the connection

1. In iMCP, turn on **Enable MCP Server** and leave the app running.
2. In Flare’s **Tools** settings, choose the **iMCP** preset. If your setup requires a client credential, enter it in **iMCP credential**. Keep it out of chat.
3. Click **Save & Connect**. If iMCP opens an approval window, check the client and services, then click **Allow**.
4. Click the tool count below iMCP in Flare to expand the list. Ask “Use iMCP to play one system sound.” Check that the result came from iMCP. Flare also has a built-in sound tool.

## Try a Calendar lookup

Turn on Calendar in iMCP. If macOS asks for access, check the permission request. In Flare, choose **Reconnect** from the menu beside iMCP and check for `events_fetch`.

> Use iMCP to show Saturday’s events. How much time is there between the first two?

![Example Saturday calendar with a car pickup and dinner on Granville Island](https://aayush9029.github.io/flare-releases/media/guides/apple-calendar-between-events.webp)

In this sample, pickup ends at half past noon and dinner starts at half past six. That gives you [six hours to plan around](https://aayush9029.github.io/flare-releases/blog/calendar-free-time-mac/).

If the preset is dimmed, check that iMCP is in Applications. If the connection times out, look for the approval window in iMCP and reconnect. To stop further calls, switch off iMCP in Flare’s **Tools** settings.
