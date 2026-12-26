# Camera setup

You need a camera with FTP transfer and a network connection: built-in Wi-Fi or Ethernet, a wireless transmitter, or a phone hotspot. Menu names differ between brands; look for "FTP transfer", "FTP server" or "network settings".

## Enter these settings

| Setting | Value |
| --- | --- |
| Protocol | FTP. Use FTPS only if your newsroom says its server supports it |
| Server / host | The address from your newsroom |
| Port | `2121`, unless told otherwise |
| Passive mode (PASV) | On |
| Username / login | Your newsroom's username. Colleagues can share it |
| Password | The key from your newsroom's CMS |
| Destination folder | Root (`/`), or leave blank |

If the camera asks which FTPS type to use, choose **explicit**. It uses the same port as FTP. Plain FTP does not encrypt your key or pictures on the way to the server.

Then turn on automatic transfer, or pick the pictures to send. Send one test picture before the job.

## Where the pictures go

The key decides the assignment, not the username or the folder. Whether a key belongs to one assignment or stays with your camera is up to your newsroom's CMS, so ask whether you need a new one for each job.

Your CMS can also rename pictures as they arrive. File types depend on the CMS too: Colombo passes on whatever the camera sends, but the CMS may accept only some formats.

## What "sent" means

When the camera reports a successful transfer, the picture is saved on Colombo's disk. Delivery to the CMS happens right after, so it may take a moment to appear. If storage or the CMS is briefly unavailable, Colombo retries without the camera.

Retries are limited. If a picture shows as sent but never appears, ask your newsroom to check it, and keep the card until your pictures are in the CMS.

## When several cameras share a server

Give each camera its own file name prefix. If two cameras send files with the same name at exactly the same moment, those pictures can be mixed up.

## If it doesn't work

| What you see | Check |
| --- | --- |
| Cannot reach the server | Is the network up? Are the address and port right? Some public Wi-Fi networks block FTP; try a phone hotspot |
| Login or password error | Retype the username and key. Ask your newsroom whether the key is still valid and its assignment still open |
| Login works, but transfer hangs or fails | Turn passive mode on. If it is on, try another network, then ask the server operator to check the [passive ports](Deployment#network) |
| Folder error | Set the destination folder to root |
| Secure connection or certificate error | Ask whether the server supports FTPS. Check the camera's date, and whether it needs a root certificate installed |
| Disconnected after a pause | Normal: idle connections close after five minutes. The camera should reconnect for the next picture |
| Sent, but not in the CMS | Wait a minute, then ask your newsroom to look up the delivery |
