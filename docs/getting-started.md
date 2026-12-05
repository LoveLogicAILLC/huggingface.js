# Get started with Hugging Face JS

This guide takes you from an empty Node.js project to two working scripts. The first sends a chat completion request with `@huggingface/inference`. The second creates and fills a model repository on the Hugging Face Hub with `@huggingface/hub`. The guide ends with links to each package's documentation.

The guide doesn't cover building agents, parsing GGUF files, or the other packages in the repository. See [Next steps](#next-steps) for links to them.

To follow it, you need:

- Node.js 18 or later. The libraries also run in modern browsers, Bun, and Deno.
- A [Hugging Face account](https://huggingface.co/join).
- Experience running a JavaScript file from a terminal.

## Install the packages

The two packages are independent, so install only the ones you need. This guide uses both:

```bash
npm install @huggingface/inference @huggingface/hub
```

Both packages are ES modules with TypeScript types included. The examples use `.mjs` files so that Node.js runs them as ES modules and allows top-level `await`.

## Create and store an access token

A Hugging Face access token identifies you to the Inference API and the Hub. Tokens start with `hf_`. If a Hub function gets a token that doesn't start with `hf_`, it throws `TypeError: Your access token must start with 'hf_'` before sending any request.

1. On Hugging Face, open [Settings > Access Tokens](https://huggingface.co/settings/tokens).
2. Create a token. A token with the **Write** role covers every example in this guide. If you only call inference and read from the Hub, a **Read** token is enough.
3. Store the token in an environment variable in your terminal:

   ```bash
   export HF_TOKEN="<your-access-token>"
   ```

The examples read the token from `process.env.HF_TOKEN`. Keep it out of source code and out of code that runs in the browser. To call the API from a front-end app, route the requests through a server that holds the token.

## Make your first inference call

`HfInference` takes your token once and passes it to every task method it exposes, such as `chatCompletion`, `textToImage`, and `translation`. Create `inference.mjs`:

```js
import { HfInference } from "@huggingface/inference";

const client = new HfInference(process.env.HF_TOKEN);

try {
	const out = await client.chatCompletion({
		model: "meta-llama/Llama-3.1-8B-Instruct",
		messages: [{ role: "user", content: "Hello, nice to meet you!" }],
		max_tokens: 512,
	});
	console.log(out.choices[0].message.content);
} catch (error) {
	// The message comes from the API, for example a missing model or an invalid token.
	console.error("Inference failed:", error.message);
}
```

Run it:

```bash
node inference.mjs
```

The script prints the model's reply. Some models, including Meta Llama models, are gated. Before you call a gated model, accept its license on its Hub page with the account that owns the token. Otherwise the request fails.

Without a `provider` argument, the request goes to the Hugging Face Inference API. To run the same model on a third-party provider, add `provider` with one of `"fal-ai"`, `"replicate"`, `"sambanova"`, or `"together"`. With a Hugging Face token, Hugging Face routes the request to the provider for you. Third-party providers require a token and support a subset of models. See [Use Inference Endpoints](./inference/README) for the supported models.

## Make your first Hub calls

The `@huggingface/hub` functions are standalone functions that each take an `accessToken` parameter. This example finds the account the token belongs to and creates a private model repository in it. It then uploads a file and lists the repository's files. Create `hub.mjs`:

```js
import { whoAmI, createRepo, uploadFile, listFiles, HubApiError } from "@huggingface/hub";

const accessToken = process.env.HF_TOKEN;

try {
	// Find the account name the token belongs to.
	const { name } = await whoAmI({ accessToken });
	const repo = { type: "model", name: `${name}/my-first-repo` };

	const { repoUrl } = await createRepo({ repo, accessToken, private: true });
	console.log("Created", repoUrl);

	// In Node.js, content can be a Blob. In browsers, you can also pass a File.
	await uploadFile({
		repo,
		accessToken,
		file: { path: "README.md", content: new Blob(["# My first repo\n"]) },
	});

	for await (const file of listFiles({ repo, accessToken })) {
		console.log(file.type, file.path);
	}
} catch (error) {
	if (error instanceof HubApiError) {
		console.error(`Hub request failed (${error.statusCode}):`, error.message);
	} else {
		throw error;
	}
}
```

Run it:

```bash
node hub.mjs
```

The script prints the repository URL and then one line for each file in the repository, including the `README.md` you uploaded. The repository appears under your account on huggingface.co.

`createRepo` fails if the repository already exists, so a second run throws a `HubApiError`. Change `my-first-repo` to a new name, or delete the repository with `deleteRepo({ repo, accessToken })`. A token with only the **Read** role can run `whoAmI` and `listFiles`, but the Hub rejects `createRepo` and `uploadFile`.

To read from public repositories, you don't need a token. For example, `listFiles({ repo: "openai-community/gpt2" })` lists the files of a public model.

## Next steps

Each package documents its own features and API:

- [`@huggingface/inference`](./inference/README): every inference task, streaming responses with `chatCompletionStream`, third-party providers, and dedicated Inference Endpoints. Its [API reference](./inference/modules) lists every method and type.
- [`@huggingface/hub`](./hub/README): committing several files at once, downloading files, deleting files and repositories, and listing models, datasets, and Spaces. Its [API reference](./hub/modules) lists every function and type.
- [`@huggingface/agents`](./agents/README): run multi-modal workflows from natural-language instructions.
- [`@huggingface/gguf`](./gguf/README): parse local and remote GGUF files.
- [`@huggingface/space-header`](./space-header/README): add the Space mini header to your app.

To load the packages from a CDN or in Deno instead of npm, see [Installation](./index#installation).
