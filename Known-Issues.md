# Client

## Expo Tunnel Mode

By default, Expo runs on a LAN network and will not work if you try to connect your phone to the Expo server over UTD public wifi. The "tunnel" setting uses ngrok to open an online connection, so the Expo server will be exposed on the Internet. Your phone can connect directly to it.

- expo start: https://nx.dev/packages/expo/executors/start
- ngrok overview: https://ngrok.com