# How to check Mac battery and storage before a download

Check your MacBook’s charge, power source, and available disk space in Flare. Learn which storage figure to use before you download and unpack a large file.

[Flare](https://aayush9029.github.io/flare-releases/blog/check-mac-battery-and-storage/) · Aayush Pokharel · 2026-12-13

Press ⇧⌘Space and ask Flare “Is my MacBook charging, and how much storage is available?” Look for the power source under the battery percentage and the available space under the storage figure.

## Will the download fit?

On the storage card, the large figure tells you how much space you’ve used. The smaller line tells you how much room you have left.

![Sample Macintosh HD gauge showing 682 GB used and 318 GB available](https://aayush9029.github.io/flare-releases/media/guides/gauge.webp)

In this example, you have 318 GB available. Suppose a project archive takes 80 GB and the sender says the extracted files take another 250 GB. Keeping both on this disk would take 330 GB. The download alone fits, but you’d be 12 GB short when you unpack it.

Check where the browser saves downloads and where you plan to extract the files. Flare checks the volume that holds your Mac account’s Application Support folder. If you’re saving to an external drive, check that drive separately in Finder. For a breakdown of what occupies your internal storage, open [System Settings → General → Storage](https://support.apple.com/guide/mac-help/change-storage-settings-mchl3d437fbc/mac).

## Is my MacBook charging?

Read the label beside Low Power Mode on the battery card.

- **Charging** means the battery is taking a charge.
- **Power adapter** means your Mac is drawing external power without reporting active charging.
- **On battery** means your Mac is using its battery.

The percentage shows the charge left today. It doesn’t measure battery health or predict how many hours the transfer will take. On a desktop Mac, expect **No battery**.

## Can I check again after moving files?

Leave the cards in view. Flare checks the battery about every 30 seconds and storage about once a minute. If you’ve scrolled away, bring the cards back into view for another reading. Once you have room for both files, you can [keep your Mac awake during the transfer](https://aayush9029.github.io/flare-releases/blog/keep-mac-awake-during-download/).
