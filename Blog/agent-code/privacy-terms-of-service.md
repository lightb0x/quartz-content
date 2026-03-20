
**Read this document**
**unless you want your code to be used as training dataset**

# Google case
Three options for `gemini-cli`
- Sign in with Google
- Gemini API key
- Vertex AI

[gemini-cli/tos-privacy](https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/tos-privacy.md)
| Login | Variant | ToS | Privacy |
|---|---|---|---|
| Google Account | - | [Gemini Code Assist](https://developers.google.com/gemini-code-assist/resources/privacy-notices) | [Gemini Code Assist](https://developers.google.com/gemini-code-assist/resources/privacy-notices) |
| Gemini API | unpaid | [Gemini API - unpaid](https://ai.google.dev/gemini-api/terms#unpaid-services) | [Google privacy policy](https://policies.google.com/privacy) |
| Gemini API | paid | [Gemini API - paid](https://ai.google.dev/gemini-api/terms#paid-services) | [Google privacy policy](https://policies.google.com/privacy) |
| Vertex API | - | [GCP](https://cloud.google.com/terms/service-terms/) | [GCP](https://cloud.google.com/terms/cloud-privacy-notice) |

In short:
- Vertex API for best privacy
- Paid --> consumer-level privacy
- Unpaid --> use my code to train Gemini

# Anthropic / CC case
[data-usage\#data-retention](https://code.claude.com/docs/en/data-usage#data-retention)

- Zero data retention (ZDR) option for enterprise
- 30-day retention
  - Commercial user by default
  - Consumer user if opt-out [here](https://claude.ai/settings/data-privacy-controls)
- 5-year retention
  - Consumer user if opt-in [here](https://claude.ai/settings/data-privacy-controls)
  - Use my code to train Claude

