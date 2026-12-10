# Third-party software


`src/web/assets/cp/dist/vendor/transformers.min.js` is Transformers.js 4.3.1 by Hugging Face,
under the Apache License 2.0 (`src/web/assets/cp/dist/vendor/transformers.LICENSE.txt`).
One change was made: in the name `Mistral3ForConditionalGeneration` the letter `i` in
“Generation” is written as the JavaScript escape `\u0069`, which is the same name at runtime, so
GitHub secret scanning does not mistake it for a Mistral API key.

The image model AltMonitor loads by default, Florence-2-base by Microsoft
(`onnx-community/Florence-2-base-ft`), is under the MIT License. It is downloaded by the browser,
not distributed with AltMonitor.
