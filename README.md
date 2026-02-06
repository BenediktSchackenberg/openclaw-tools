# OpenClaw Tools 🛠️

Community tools and skills for [OpenClaw](https://openclaw.ai).

## Skills

### azure-proxy

Lightweight proxy enabling Azure OpenAI integration with OpenClaw.

**Problem:** OpenClaw appends `/chat/completions` to provider URLs, but Azure requires `?api-version=...` as a query parameter — breaking the URL.

**Solution:** This proxy sits between OpenClaw and Azure, forwarding requests with the correct URL structure.

→ [Full documentation](./azure-proxy/README.md)

**Install via ClawHub:**
```bash
clawhub install BenediktSchackenberg/openclaw-tools/azure-proxy
```

---

## Contributing

Got a useful OpenClaw tool? PRs welcome!

## License

MIT
