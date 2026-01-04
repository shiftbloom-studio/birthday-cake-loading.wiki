1. **Signals** are detected on the client or inferred on the server (client hints).
2. **Tiering** turns signals into a tier with conservative downgrade rules.
3. **Features** map tier + signals to capability flags.
4. **Layering/Upgrading** gates content and loads enhancements when allowed.
5. **Overrides** (optional) allow a runtime session override for testing or demos.

```
Signals → Tier → Features → Layer/Upgrade gating
```
