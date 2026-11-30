# CCTV and IP Camera Installation Guide

Reference checklist for planning and installing an IP CCTV system. Written by Ahmed Elsayed as a personal study and reference project.

## 1. Plan

- Walk the site and list the areas: entrances, exits, parking, corridors, cash points, server room.
- Choose camera type: dome (indoor), bullet (outdoor), PTZ (large areas).
- Resolution: 4 MP is a good default; use more only where detail matters (plates, faces).
- Mark each camera position on a floor plan and note the cable path.

## 2. Network design

- Put cameras on their own VLAN (for example VLAN 50, 192.168.50.0/24).
- Use a PoE switch. Check the total PoE budget against the number of cameras.
- Cat6 cable, 90 m maximum per run.
- Use fixed IP addresses for cameras and the NVR.
- Block internet access for the camera VLAN unless remote viewing needs it.

## 3. Storage calculation

Storage (GB) is roughly: bitrate (Mbps) x 0.45 x hours per day x days x cameras.

Example: 16 cameras at 4 Mbps, 24 hours, 30 days = about 4 x 0.45 x 24 x 30 x 16 = 20,736 GB (about 21 TB). Use H.265 and motion recording to reduce it.

## 4. Installation steps

1. Run cables and label both ends.
2. Mount cameras and aim them. Avoid pointing at direct light.
3. Connect the cameras to the PoE switch and the switch to the NVR.
4. Change default passwords on every camera and the NVR.
5. Set date, time and NTP so footage timestamps are correct.
6. Configure recording (continuous plus motion), retention and alarms.
7. Test playback and export a clip.

## 5. Security

- Strong, unique passwords and a separate viewer account with limited rights.
- Update the firmware.
- Do not expose the NVR directly to the internet. Use a VPN for remote access.

## 6. Troubleshooting

- Camera offline: check PoE power, cable and IP conflict.
- Image blurry or dark at night: clean the lens, check the IR reflection from a dome cover or wall.
- Recording stops: check disk health and the retention settings.

## Topics covered

IP cameras, NVR, PoE, VLAN, storage sizing, remote access, camera security.
