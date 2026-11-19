## AI Provider LiteLLM

Connect Backdrop’s AI features to models served through a LiteLLM proxy. Use one proxy address to reach models from several services. Use it for chat, text generation, and search embeddings. Vision and tool calling depend on the model and proxy configuration.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module. A reachable LiteLLM proxy is required.
2. Open **AI settings** at `admin/config/ai/settings` and enable **LiteLLM**.
3. Set **LiteLLM Server URL** to your proxy address and save. The default is `http://localhost:4000`. The adapter accepts a URL with or without `/v1`.
4. The provider exposes a server URL field in AI settings. For an authenticated proxy, manage its key through the Key module and site-managed `ai.settings` configuration as described below.

## Try it

Choose a model alias defined on the proxy and run a short chat request. Choose an embedding alias for semantic search. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Managed proxy settings

For an authenticated proxy, store the master or virtual key as a Backdrop authentication key at `admin/config/system/keys`. With site-managed config, set `providers.litellm.api_key` in `ai.settings` to the Key machine name. Reapply this managed configuration after saves in the Providers form, which has no LiteLLM key selector. Keep the raw secret in the Key provider.

The adapter reads the proxy address from `ai_provider_litellm.settings` under `base_url`. If the saved form value and the connection address differ, check that config value.

[LiteLLM Proxy quick start](https://docs.litellm.ai/docs/proxy/quick_start)

## Model discovery and requests

The proxy serves the model aliases at `/v1/models`. Model capabilities come from the proxy’s root-level `/model/info` endpoint. Without metadata, all aliases remain eligible for chat. Embedding, vision, and tool selectors need metadata or a manual capability override.

The adapter supports streaming chat and completions, single and batch embeddings, and tool calls. Vision, reasoning, and audio-input metadata depend on the proxy model. Dedicated image generation, speech, and moderation operations are unavailable.

## Troubleshooting

- For a connection error, check that the proxy is running and reachable from the Backdrop server. In containers, use the proxy service hostname if it runs in another container.
- For a missing model, verify the key can see its alias at `/v1/models`.
- If the model appears in the catalog but is missing from an operation selector, check `/model/info` and review **Model capabilities**.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_litellm/issues)
