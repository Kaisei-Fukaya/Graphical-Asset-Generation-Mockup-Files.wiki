Generator nodes produce new assets by interpreting inputs.

## Image from Text

The Image from Text node produces bitmap images based on provided text prompts.<br/>
-Different machine-learning models can be selected from the "Models" dropdown.<br/>
-For example models may be similar to [DALL·E 2](https://openai.com/dall-e-2/) or [Stable Diffusion](https://github.com/CompVis/stable-diffusion)

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191208868-69091ab3-6195-4965-a592-d88b80dc3487.png)|![image](https://user-images.githubusercontent.com/32553821/191712989-325d998f-c573-41e8-879a-651a4e782138.png)|


## Mesh from Photo

The Mesh from Photo node produces textured meshes from photographic images.<br/>
-The "Input Type" can be switched between "Single-view" and "Multi-view".<br/>
-When set to "Single-view" a single photo input is required.<br/>
-When set to "Multi-view" four photo inputs are required, with each representing a subject at different viewing angles. This results in higher quality outputs.<br/>
-Different machine-learning models can be selected from the "Models" dropdown.<br/>
-These models specialise in specific types of asset so it is important to pick the correct one for the task.<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191209485-e70e4724-3ba9-4767-bddc-d317a8b9859d.png)|![image](https://user-images.githubusercontent.com/32553821/191714886-796e020d-0c4c-4b0d-84f0-c20ae1bd548a.png)|

## Mesh from Sketch

The Mesh from Photo node produces meshes from hand-drawn images.<br/>
-The "Input Type" can be switched between "Single-view" and "Multi-view".<br/>
-When set to "Single-view" a single sketch input is required.<br/>
-When set to "Multi-view" four sketch inputs are required, with each representing a subject at different viewing angles. This results in higher quality outputs.<br/>
-Different machine-learning models can be selected from the "Models" dropdown.<br/>
-These models specialise in specific types of asset so it is important to pick the correct one for the task.<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191212544-a766ffb1-486f-4eaf-b6da-c0b54e122266.png)|![image](https://user-images.githubusercontent.com/32553821/191717150-0736f62c-f808-4dd9-abb6-adc5ebcbcc6d.png)|

## Interpolator 3D

The Interpolator 3D node generates a new textured mesh based on two provided textured meshes.<br/>
-Different machine-learning models can be selected from the "Models" dropdown.<br/>
-These models specialise in specific types of asset so it is important to pick the correct one for the task.<br/>
-A slider determines the similarity of the output asset to either input. By default this is in the middle, meaning that outputs will have "equal" similarity to both inputs.<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191226297-cddc131a-959a-4f18-bee9-feab6a09c5f9.png)|![image](https://user-images.githubusercontent.com/32553821/191715091-8262c193-dd1f-4166-8cd1-06fd2a6ec5f2.png)|

## Style Transfer 2D

The Style Transfer 2D node generates an image by combining the content and style of two different bitmap inputs.
-Different machine-learning models can be selected from the "Models" dropdown.<br/>
-For example models may be similar to [this](https://github.com/jcjohnson/neural-style#neural-style).<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191234739-ebb055a4-e2dd-42fd-9f15-ac5f27671501.png)|![image](https://user-images.githubusercontent.com/32553821/191715214-c28c1051-0469-45f8-895d-7534063aa1da.png)|

## Style Transfer 3D

The Style Transfer 3D node generates a textured mesh by combining the content and style of two different textured mesh inputs.
-Different machine-learning models can be selected from the "Models" dropdown.<br/>
-For example models may be similar to [this](https://nv-tlabs.github.io/3DStyleNet/).<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191237971-9ea4557e-ce39-4665-a342-b856499b152f.png)|![image](https://user-images.githubusercontent.com/32553821/191715315-1dcbc128-df29-4ddc-b767-47e3c98fb1f3.png)|

## Object Distributor

