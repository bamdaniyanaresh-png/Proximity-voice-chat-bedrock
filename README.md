🎙️ Proximity Voice Chat for Minecraft Bedrock

An Android Native Voice Chat Mod for LeviLauncher

Bring proximity voice chat to Minecraft Bedrock Edition on Android. Talk with your friends directly inside Minecraft using a Room Number and PIN system, powered by an Opus audio codec and a UDP relay server.

Developed by Naresh Gaming.

---

📖 About the Project

Proximity Voice Chat is an experimental Android native mod designed for Minecraft Bedrock Edition running through LeviLauncher.

The project connects players through a voice relay server. Players can join the same voice room using a Room Number and optional PIN, allowing them to communicate without relying on external voice chat applications.

The goal is to bring a Java-style voice chat experience to Minecraft Bedrock mobile players.

✨ Features

- 🎤 In-game microphone support.
- 🔊 Real-time voice communication.
- 📡 UDP-based voice relay server.
- 🎧 Opus audio encoding and decoding.
- 👥 Room-based multiplayer voice chat.
- 🔐 PIN protection for private rooms.
- 📍 Proximity-based voice volume.
- 🎚️ Individual player volume controls.
- 🔇 Microphone and Deafen controls.
- 📱 Android ARM64 native support.

⚙️ How It Works

The project uses a client-server architecture.

Audio flow:

Minecraft Bedrock Player
          |
      Microphone
          |
      Opus Encoder
          |
       UDP Network
          |
    Voice Relay Server
          |
       UDP Network
          |
      Opus Decoder
          |
        Speaker

The mod reads player position from the game and uses distance information to control voice volume.

Proximity System

- Full voice volume up to 4 blocks.
- Voice gradually fades with distance.
- Silent at 48 blocks.
- Players in different dimensions cannot hear each other when position detection is working.

If the game position hook is unavailable on an unsupported version, players in the same room can still hear each other without distance-based separation.

🏗️ Project Components

Component| Purpose
Android Native Mod| Handles in-game voice chat
Native ".so" Library| Runs the native mod code
Opus Codec| Compresses and decompresses voice
UDP Relay Server| Transfers voice between players
Room System| Separates voice chat groups
PIN System| Provides room privacy

📱 Requirements

- Android device with ARM64 support.
- LeviLauncher Android.
- Minecraft Bedrock Edition.
- Microphone permission.
- Internet connection.
- A reachable UDP voice relay server.
- Compatible mod build for your game version.

The currently documented game bridge targets Minecraft 1.26.6X.X. Compatibility with other builds should be tested separately.

🚀 Setup and Development

1. Prepare the Server

The voice relay server can run on a PC, VPS, or Termux Android device with a public UDP address.

Example:

python3 server/server.py 24454 48

Arguments:

- "24454" — UDP server port.
- "48" — Voice range in blocks.

Make sure the UDP port is reachable from the internet.

2. Build the Android Mod

The mod project is designed to integrate with the LeviLauncher Android repository.

Place the project in:

examples/voice-chat-mod/

Alternatively, use the project's GitHub Actions workflow when available.

Build the mod with your voice server address configured.

3. Install and Test

1. Import the generated ".levipack" into LeviLauncher.
2. Allow microphone permission.
3. Start Minecraft.
4. Open the Voice Chat Mod Menu.
5. Enable Voice Chat.
6. Select a Room Number from 1–99.
7. Enter a PIN if required.
8. Give your friends the same Room Number and PIN.

Everyone in the same room can communicate through the relay server.

🎮 In-Game Controls

Control| Function
Volume| Adjust voice volume
Room| Select voice room
Room PIN| Set room privacy
Mic| Enable or disable microphone
Deaf| Stop receiving voice
Player Volume| Adjust individual player volume
TEST| Test position settings

🔧 Technical Details

- Platform: Android ARM64
- Architecture: Native Android Library
- Audio Codec: Opus
- Transport: UDP
- Integration: LeviLauncher Android
- Game: Minecraft Bedrock Edition
- Voice System: Room-based and proximity-based

🛠️ Development Status

This project is under active development.

The current focus is improving game-version compatibility, voice communication reliability, proximity detection, and the overall multiplayer experience.

Contributions, testing, and technical feedback are welcome.

🤝 Credits and Third-Party Components

- Naresh Gaming — Project development.
- Opus — Audio codec (BSD-3-Clause).
- BedrockTools — Game bridge reference (MIT).
- LeviLauncher Android — Example project structure (Apache-2.0).
- preloader-android — Native loading integration.

See "THIRD_PARTY_NOTICES.md" (THIRD_PARTY_NOTICES.md) for additional license information.

📬 Contact and Support

Developer: Naresh Gaming

YouTube: https://youtube.com/@nareshgamingback

GitHub: https://github.com/bamdaniyanaresh-png

Issues and technical suggestions are welcome through GitHub Issues.

📄 License

This project is released under the MIT License.

Copyright (c) 2026 bamdaniyanaresh-png.

See "LICENSE" (LICENSE) for details.
