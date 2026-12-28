# Configuration

Keep only non-secret settings in this folder.

Safe examples:
- timezone: `Asia/Kolkata`
- per-platform daily posting limits
- preferred posting windows

Never commit:
- API keys
- OAuth client secrets
- access or refresh tokens
- passwords
- private service-account JSON files

Put secrets in the chosen backend provider's encrypted environment/secrets settings.
