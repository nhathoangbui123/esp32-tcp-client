# ESP32 TCP client

A small ESP-IDF example. The ESP32 connects to Wi-Fi, opens a TCP socket to a server (for example a Raspberry Pi), sends a message every 500 ms and logs the reply.

## Settings

Copy the example file, then fill in your own values. `secrets.h` is ignored by Git.

```bash
cp main/secrets.example.h main/secrets.h
```

Set the server address in `main/app_main.cpp`:

```c
#define HOST_IP_ADDR "192.168.0.200"
#define PORT 1234
```

## Build and flash

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```

## Test without a Raspberry Pi

Run a simple server on your computer, then type a line and press Enter to reply:

```bash
nc -l 1234
```

## License

See [LICENSE](LICENSE).
