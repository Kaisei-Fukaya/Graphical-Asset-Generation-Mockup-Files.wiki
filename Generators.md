Generator nodes produce new assets by interpreting inputs.

## Image from Text

The Image from Text node produces bitmap images based on provided text prompts.<br/>
* Different machine-learning models can be selected from the "Models" dropdown.<br/>
* For example models may be similar to [DALL·E 2](https://openai.com/dall-e-2/) or [Stable Diffusion](https://github.com/CompVis/stable-diffusion)<br/>
* The default resolution is 512x512 pixels, however you can provide your own resolution values via the "Resolution Width" and "Resolution Height" inputs.

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191963505-08105af7-5f12-431f-9dd6-e7396421eeff.png)|![image](https://user-images.githubusercontent.com/32553821/191963639-9697008f-34da-4794-b44d-9996fcf6b5d5.png)|


## Mesh from Photo

The Mesh from Photo node produces textured meshes from photographic images.<br/>
* The "Input Type" can be switched between "Single-view" and "Multi-view".<br/>
* When set to "Single-view" a single photo input is required.<br/>
* When set to "Multi-view" four photo inputs are required, with each representing a subject at different viewing angles. This results in higher quality outputs.<br/>
* Different machine-learning models can be selected from the "Models" dropdown.<br/>
* These models specialise in specific types of asset so it is important to pick the correct one for the task.<br/>
* By default this node will provide one output per input, however you can specify how many results to generate per input via the "Amount to generate" port.

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191963784-9f18d315-ab7d-44ea-af3b-3ac128874d0a.png)|![image](https://user-images.githubusercontent.com/32553821/191963851-5ddaf642-ca62-416a-8782-a18138b766c9.png)|

## Mesh from Sketch

The Mesh from Photo node produces meshes from hand-drawn images.<br/>
* The "Input Type" can be switched between "Single-view" and "Multi-view".<br/>
* When set to "Single-view" a single sketch input is required.<br/>
* When set to "Multi-view" four sketch inputs are required, with each representing a subject at different viewing angles. This results in higher quality outputs.<br/>
* Different machine-learning models can be selected from the "Models" dropdown.<br/>
* These models specialise in specific types of asset so it is important to pick the correct one for the task.<br/>
* By default this node will provide one output per input, however you can specify how many results to generate per input via the "Amount to generate" port.


| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191963927-24aa7512-29dc-4417-b6f5-12a10a2a3d33.png)|![image](https://user-images.githubusercontent.com/32553821/191963976-640703ee-14be-4fcf-953f-20033e41a294.png)|

## Interpolator 3D

The Interpolator 3D node generates a new textured mesh based on two provided textured meshes.<br/>
* Different machine-learning models can be selected from the "Models" dropdown.<br/>
* These models specialise in specific types of asset so it is important to pick the correct one for the task.<br/>
* A slider determines the similarity of the output asset to either input. By default this is in the middle, meaning that outputs will have "equal" similarity to both inputs.<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191226297-cddc131a-959a-4f18-bee9-feab6a09c5f9.png)|![image](https://user-images.githubusercontent.com/32553821/191715091-8262c193-dd1f-4166-8cd1-06fd2a6ec5f2.png)|

## Style Transfer 2D

The Style Transfer 2D node generates an image by combining the content and style of two different bitmap inputs.
* Different machine-learning models can be selected from the "Models" dropdown.<br/>
* For example models may be similar to [this](https://github.com/jcjohnson/neural-style#neural-style).<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191234739-ebb055a4-e2dd-42fd-9f15-ac5f27671501.png)|![image](https://user-images.githubusercontent.com/32553821/191715214-c28c1051-0469-45f8-895d-7534063aa1da.png)|

## Style Transfer 3D

The Style Transfer 3D node generates a textured mesh by combining the content and style of two different textured mesh inputs.
* Different machine-learning models can be selected from the "Models" dropdown.<br/>
* For example models may be similar to [this](https://nv-tlabs.github.io/3DStyleNet/).<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191237971-9ea4557e-ce39-4665-a342-b856499b152f.png)|![image](https://user-images.githubusercontent.com/32553821/191715315-1dcbc128-df29-4ddc-b767-47e3c98fb1f3.png)|