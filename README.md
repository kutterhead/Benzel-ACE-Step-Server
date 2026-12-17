## Integration with BenzelDAW

ACE-Step Server integrates with **BenzelDAW**, a free digital audio workstation for Windows developed by Benzel Label Studios.

To use with the DAW open acestep-server.exe copy your local url something like http://192.168.1.128/4002 (it depends of your net), them copy the url in the Settings->Files acestep server url field. The server have to be in a computer on the same net but don´t need to be in the same computer. Used in a different computer allows to save VRAM memory.

Ace step can generate music and voice from text prompts or from text and audio.
Generate AI-powered music directly from your DAW and incorporate the results into your projects alongside MIDI instruments, audio recordings, and effects.

- [Discover BenzelDAW](https://github.com/kutterhead/BenzelDAW)
- [Download BenzelDAW 2.0 Basic](https://github.com/kutterhead/BenzelDAW/releases/tag/v2.0)
- [Explore BenzBrain AI Extension](https://github.com/kutterhead/BenzelDAW/releases/tag/benzbrain-v1.0)


# Benzel-ACE-Step-Server
ACE-Step Server for Windows
Benzel Label's standalone HTTP server runs ACE-Step locally for music generation.
The Windows build includes Python and PyTorch. Use an NVIDIA GPU with a
compatible driver for CUDA acceleration.
Download every archive volume into the same folder and extract the first
volume (.7z.001) using 7-Zip. Keep the executable and _internal together.
Start acestep-server.exe from a writable folder. The first run needs
internet access and disk space for the model.
Open http://localhost:8000/ and check http://localhost:8000/health.
Wait for model_loaded to become true before generating audio.
In BenzelDAW, use http://localhost:8000 as the ACE-Step server address.
Stop the server with Ctrl+C in its console.
The server listens on all network interfaces. Use a trusted network and restrict
incoming connections with your firewall. Keep the API off the public internet.
Licensing
Copyright 2026 Benzel Label. Original server contributions are distributed under
Apache 2.0. See NOTICE for changes to
ACE-Step. The Windows package includes
separately licensed components documented in ThirdPartyLicenses/INDEX.tsv
and ThirdPartyLicenses/RUNTIMES.txt. Their respective terms apply.
Contact: info@benzellabel.com
