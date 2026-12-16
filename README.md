# RFID IoTC Console 1.1.0 for Windows x64

[**Download Windows x64 (212 MB)**](https://github.com/ep7199/RFID-IoTC-Releases/releases/download/v1.1.0/RFID-IoTC-Console-1.1.0-Win.zip) · [Release notes](https://github.com/ep7199/RFID-IoTC-Releases/releases/tag/v1.1.0) · [SHA-256](SHA256SUMS.txt)

[Download and launch](#download-and-launch) · [First connection](#first-connection) · [Academy](#academy) · [Troubleshooting](#troubleshooting)

Connect a Zebra reader, review IoT Connector settings, monitor live reads and compare benchmark runs. Available features vary by reader.

> **Need the macOS version?** Please contact the project maintainer privately to request a copy.

## Before you start

| Reader | Minimum firmware for this release |
|---|---|
| FX9600 | `3.32.37` |
| ATR7000 (ATR) | `3.32.37` |
| FXR90 | `5.0.12` |
| FXR60 | `5.0.12` |

Check the firmware in the reader interface. If upgrading, export your Workspace and audits, stop inventory and close the previous version.

## Download and launch

1. Download [RFID-IoTC-Console-1.1.0-Win.zip](https://github.com/ep7199/RFID-IoTC-Releases/releases/download/v1.1.0/RFID-IoTC-Console-1.1.0-Win.zip). The automatic *Source code* downloads do not contain the Windows app. Use the [checksum in this repository](SHA256SUMS.txt) for the partner ZIP.
2. [Verify the ZIP](#verify-the-zip). The launcher is unsigned. If the hash differs or Windows blocks the app, contact the distributor.
3. Choose **Extract All** and open the extracted folder. Run **RFID IoTC Console.exe**. Keep the `runtime` folder next to the executable.
4. Leave the launcher running. The dashboard opens in your browser. Click **Open console** to reopen it at `http://127.0.0.1:3000/` by default.

You need .NET Framework 4.8 and a current browser such as Edge or Chrome. Node.js, Mosquitto and the full Academy course are included.

## First connection

1. Use a trusted private test network. The integrated broker accepts anonymous connections.
2. Replace **Reader IP Address** with the **reader’s IP**. Enter the reader’s **Username** and **Password**. Click **CONNECT TO DASHBOARD**.
3. If prompted, review MQTT settings before applying changes. For the integrated broker use the **computer’s IP** reachable from the reader and TCP port **10883**. Using `localhost` on the reader would point to the reader itself. If you use an external broker, keep its settings and review **IOTC Config**.
4. Check **Diagnostics**. On FX or FXR, check antennas in **RF Config**, open **Live View**, press **Start** and present a tag. For ATR7000 location events, use **ATR Map** with the corresponding reader event stream configured.
5. Press **Stop** and wait for both reader confirmation and capture completion. **Force close** only ends the local capture. Check the reader if confirmation is missing. Save recordings before closing the Windows launcher.

## Academy

**From inside the app**

1. Connect to your reader with **CONNECT TO DASHBOARD**.
2. In the left sidebar, select **◉ Diagnostics**.
3. At the top of **Reader Diagnostics**, click **Academy ↗** next to **Export support JSON**. The course opens in a new browser tab.
4. Select your language, choose a chapter and press **Play**. Return to the console tab to try the exercise.

**Without a reader**

Click **Academy** in the Windows launcher. You can also open `runtime/Academy/Inicio.html` directly from the extracted folder.

The 20 lessons include recorded English and Spanish audio. Italian, French, Arabic, Polish and German offer subtitles and optional narration using installed voices. The first video shows a different launcher. Follow the [Windows launch steps](#download-and-launch) above.

## Troubleshooting

- **Port busy.** Check for an earlier session or a second broker. If you change the broker port, update the reader endpoint too.
- **No reads.** Verify the computer IP, network access to TCP 10883, DATA and CONTROL topics in **IOTC Config** and connection status in **Diagnostics**.
- **Support.** Include reader model, firmware, OS, console version and error message. Review the diagnostics report first. Keep passwords, EPCs and RAW recordings private.

## Verify the ZIP

Open PowerShell in your download folder and run the following check. Continue only if it returns `True`. If it returns `False`, stop and contact the distributor.

```powershell
$expected = 'e078f2ae44e5e51a056d8a17eaf6fff1793100ba593b4d6aa23e6eda7640fa52'
(Get-FileHash -LiteralPath '.\RFID-IoTC-Console-1.1.0-Win.zip' -Algorithm SHA256).Hash -eq $expected
```
