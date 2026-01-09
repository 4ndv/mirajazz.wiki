Here's (non exhaustive) list of things you need to check when forking:

1. Prior Rust knowledge is a must for this, because you really don't want to debug multithreaded Rust without it, trust me
2. If you have device from AKP03 (aka N3) or AKP153 (aka HSV293) families which isn't supported yet (due to missing VID/PID pairs for example), it's better to open Pull Requests for my plugins. If it's some other device, then continue with the fork path. It'll be better to start with AKP03 plugin as a reference, because it's a bit more full-featured (has handlers for encoders, for example)
3. Change project name and author in Cargo.toml, manifest.json, and justfile, do not use `st.lynx.` prefix for plugin UUIDs, because that's my domain. If you don't own any, use `com.github.your-github-username.your-repo-name`
4. Your starting points would be mappings.rs and device.rs. In mappings.rs you'll find most of the important consts, and in device.rs most of the "setup" code
5. In connect function of device.rs there is Device::connect call. The most important argument is protocol_version, which separates "old" and "new" protocols. The main difference between them is a packet length, 512 or 1024 bytes, and some button state handling quirks. There is some documentation about that in README
6. DeviceNamespace: It must be unique between all the plugins, and also must be 2 characters long, so don't use 99 or n3. It must be the same between manifest.json and a const inside of mappings.rs. That's a device id prefix by which OpenDeck decides where to route events
7. Bring your own input handling logic in inputs.rs
8. Don't forget about udev rules, and also rename the file with the rules
9. Hard-forks (without git history) are fine, but please leave a link to original repo :)
10. Note the GPLv3 license of the plugins, do not use more permissive licenses like MIT / Apache / MPL
11. Feel free to ask for assistance in OpenDeck Discord on `#non-elgato-devices` channel and ping me ([at]loonks). Most of the time I'm offline on discord, but I do see all the notifications