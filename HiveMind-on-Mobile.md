This page goes over a few steps to access HiveMind (development server) from an iPhone. It's assumed the development server is running on a MacOS computer.

1. In `packages/client/vite.config.ts`, add the following server configuration to the `defineConfig` body:
```
server: {
  host: '0.0.0.0',
  port: 5173,
}
```
2. In `packages/server/src/index.ts`, add `hostname: '0.0.0.0'` as an argument to the `Bun.serve` function.
3. Turn on "Internet Sharing" from the `System Settings > Sharing > Internet Sharing` page.
4. From the same settings page, set "Share your connection from" to "Wi-Fi".
5. In the "To devices using" section of the page, toggle on "iPhone USB" options.
6. Select "Done".
7. In `System Settings > Network > Wi-Fi`, click on "Details..." next to your current network. Scroll down and record the value labelled "IP address" - this is `<your-local-ip-address>`.
8. In `packages/client/src/api.ts`, set `baseURL` to `'http://<your-local-ip-address>:3000'`

You should be good to go!
 