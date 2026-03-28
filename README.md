# DASH Video Streaming Project
## CSI_6_SIT — Smart Internet Technologies | LSBU
**Author:** Louis Marsilian Bogdan | **Student ID:** 4115623

## Project Overview
End-to-end DASH video streaming experimentation using FFmpeg, Apache, and Linux Traffic Control (tc) to evaluate the impact of network artifacts on perceived video quality (MOS).

## Repository Structure
```
dash_project/
├── videos/
│   ├── raw/          # Original downloaded HD videos
│   └── encoded/      # FFmpeg transcoded representations (1.5, 2.0, 4.0 Mbps)
├── dash_output/      # DASH segments (.m4s) and manifests (.mpd)
├── server/           # Apache web server config
└── README.md
```

## Requirements
- Ubuntu Linux (tested on Ubuntu 25.10)
- FFmpeg 7.x
- Apache2
- iPerf3
- Linux tc (iproute2)

## Installation & Deployment

### 1. Install Dependencies
```bash
sudo apt update
sudo apt install ffmpeg apache2 iperf3 -y
```

### 2. Transcode Videos to DASH Representations
```bash
ffmpeg -i videos/raw/video1.mp4 \
  -map 0:v -map 0:a -b:v 1500k -b:a 128k videos/encoded/video1_1500k.mp4 \
  -map 0:v -map 0:a -b:v 2000k -b:a 128k videos/encoded/video1_2000k.mp4 \
  -map 0:v -map 0:a -b:v 4000k -b:a 128k videos/encoded/video1_4000k.mp4
```

### 3. Generate DASH Manifest
```bash
ffmpeg -i videos/encoded/video1_1500k.mp4 \
       -i videos/encoded/video1_2000k.mp4 \
       -i videos/encoded/video1_4000k.mp4 \
  -map 0:v -map 0:a -map 1:v -map 1:a -map 2:v -map 2:a \
  -use_timeline 1 -use_template 1 \
  -adaptation_sets "id=0,streams=v id=1,streams=a" \
  -f dash dash_output/video1.mpd
```

### 4. Serve via Apache
```bash
sudo cp -r dash_output/* /var/www/html/dash/
sudo systemctl start apache2
# Stream URL: http://<server-ip>/dash/video1.mpd
```

### 5. Network Traffic Control Scenarios
```bash
# Scenario A — TBF
sudo tc qdisc add dev wlp3s0 root handle 1: tbf rate 2.5mbit burst 20k latency 50ms

# Scenario B — HTB
sudo tc qdisc add dev wlp3s0 root handle 1: htb default 10
sudo tc class add dev wlp3s0 parent 1: classid 1:10 htb rate 2.5mbit ceil 5mbit burst 20k

# Scenario C — Traffic Policing (Ingress)
sudo tc qdisc add dev wlp3s0 ingress
sudo tc filter add dev wlp3s0 parent ffff: protocol ip prio 1 u32 \
  match ip src 0.0.0.0/0 police rate 3.5mbit burst 20k drop flowid :1
```

### 6. iPerf3 — 1 Mbps TCP Test
```bash
# On server:
iperf3 -s
# On client:
iperf3 -c <server-ip> -b 1M -t 60
```

## DASH Player
Play streams using [dash.js](https://reference.dashif.org/dash.js/) or [Bitmovin Player](https://bitmovin.com/mpeg-dash-open-source-player-tools):
- Video 1: `http://<server-ip>/dash/video1.mpd`
- Video 2: `http://<server-ip>/dash/video2.mpd`
