# P2P File Sharing

A BitTorrent-like file sharing system: a central tracker knows who has which file, and peers transfer the pieces directly to each other. Computer Networks course project, 2024.

[![Video demo](https://img.youtube.com/vi/cTxnDhX-uRk/0.jpg)](https://youtu.be/cTxnDhX-uRk)

## How it works

- **`tracker/`** (Node.js, Express, MongoDB): registers peers, stores file metadata, and returns the peers that hold a file.
- **`node/`** (Python, Tkinter): the peer app. It splits files into pieces, shares them, downloads from other peers, and shows progress in a GUI.

## Run locally

You need Node.js, Python 3.7+ with Tkinter, and a MongoDB database.

Start the tracker:

```sh
cd tracker
cp .env.example .env    # fill in your MongoDB details
npm install
npm run dev
```

Start one or more peers:

```sh
cd node
pip install -r requirements.txt
python gui.py
```

Peers use `http://localhost:8081` by default. Set `TRACKER_HOST` to use another tracker.

## Usage

1. In one peer, choose **Share File** and copy the magnet link.
2. In another peer, choose **Download File** and paste the link.
