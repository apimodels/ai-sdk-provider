## Background

Add documentation for the published [`apimodels-ai-sdk-provider`](https://www.npmjs.com/package/apimodels-ai-sdk-provider) community provider ([source](https://github.com/apimodels/ai-sdk-provider)). It implements the AI SDK 7 V4 interfaces for language, embedding, image and video models on [apimodels.app](https://apimodels.app), a multi-model API that serves Claude, GPT, Gemini, Qwen, DeepSeek, GPT Image, Nano Banana, Seedream, Veo, Kling, Seedance and other models with one API key.

## Summary

Docs only, no package changes:

- Add `content/providers/05-community-providers/60-apimodels.mdx`, the apimodels.app provider page.
- List apimodels.app at the end of the community providers list in `content/docs/02-foundations/02-providers-and-models.mdx`.

Both files pass `oxfmt --check` with the repository's `.oxfmtrc.jsonc`. All TypeScript code blocks on the page type-check against the published package and `ai@7.0.173`.

## End-to-End Verification

Run against the live apimodels.app API with `ai@7.0.173` and the provider code released as `apimodels-ai-sdk-provider@0.1.0`:

- `generateText` and `streamText` with `qwen3.8-flash`: returned the expected text.
- `embed` with `text-embedding-3-small`: 1536-dimensional embedding.
- `generateImage` with `flux-2-klein-4b`, `aspectRatio: '16:9'`: 1344x768 JPEG, task id and charged amount in `providerMetadata.apimodels.images`.
- `experimental_generateVideo` with `veo-3.1-fast-fhd`, `aspectRatio: '16:9'`: MP4 returned through `doStart` / `doStatus` polling in about 150 seconds.
- Capability table rows (`claude-haiku-5-5`, `gpt-5.6-luna`, `qwen3.8-flash`): image input, `Output.object`, tool calling with `generateText`, and tool calls streamed with `streamText` were each run once per model.

After publishing, a fresh `pnpm add apimodels-ai-sdk-provider@0.1.0 ai@7.0.173` install was smoke-tested with `generateText`.

The provider package also has offline tests with a mocked fetch for task submission, polling, failures, frame-image mapping, file uploads and request headers.

## Checklist

- [x] All commits are signed (PRs with unsigned commits cannot be merged)
- [ ] Tests have been added / updated (for bug fixes / features)
- [x] Documentation has been added / updated (for bug fixes / features)
- [ ] A _patch_ changeset for relevant packages has been added (for bug fixes / features - run `pnpm changeset` in the project root)
- [x] I have reviewed this pull request (self-review)

🤖 Generated with [Claude Code](https://claude.com/claude-code)
