# Leyline SDK

Read the package README for installation and runnable examples. Use the
[API and SDK reference](https://leylinedb.com/docs/) for method inputs,
outputs, permissions, and errors.

The SDK uses `https://api.leylinedb.com` by default where the client supports
a default endpoint. Authenticate with a Leyline credential and keep the
credential outside source code. For paginated operations, keep the original
filters and follow the next-page token until it is absent. When resuming a
write, reuse the original inputs and client token.
