# fffffffffffffffffffffffxcvcxvxcvxcvxcvxv

## Alloy

Run the safe repository inspection page with:

```sh
docker compose -f docker-compose.alloy.yaml up -d
```

The page listens on port 3000. The repository's only program artifact is an
obfuscated Windows .NET executable. It is intentionally not executed by the
Alloy environment because static inspection indicates remote administration,
persistence, environment-detection, and plugin-execution behavior.
