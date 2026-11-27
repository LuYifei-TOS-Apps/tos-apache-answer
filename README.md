# Apache Answer for TOS 7

Apache Answer hosts a searchable question-and-answer community. This package runs upstream Apache Answer 2.0.3 on x86_64 and aarch64.

From a trusted network, open the app from App Center or visit `http://NAS:19162` and complete the setup wizard before allowing others to connect. Select SQLite for a self-contained install, set the site URL to the address members will use, and create an administrator account with a unique password. Configure your mail service in the admin panel if members need email registration and notifications. Use a trusted HTTPS proxy when providing access outside your LAN.

The package runs as UID and GID 1000. The `/data` mount holds the SQLite database, uploads and configuration. Back up that directory and account for any externally configured database or storage when planning recovery.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://github.com/apache/answer)
