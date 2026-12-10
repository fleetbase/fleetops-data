> v0.2.6 ~ "A driver's rating figures stay on the server"

---
## Fixed

- **The `driver` serializer no longer sends `rating_average` and `rating_count`.** The server works them out from customers' ratings and the driver resource does not return them, so they were sent back empty and saving a driver failed on Fleet-Ops servers before v0.7.5. ([fleetbase/fleetbase#805](https://github.com/fleetbase/fleetbase/issues/805))

---
## Upgrading
No changes needed.

---
## Need help?
- [GitHub Discussions](https://github.com/fleetbase/fleetbase/discussions)
- [Discord](https://discord.gg/HnTqQ6zAVn)
---
