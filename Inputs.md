Input nodes allow for external data to be provided to the graph, either for training nodes that use machine-learning models, or providing inputs during generation.

### Image Input
Provides Bitmap inputs via the provided file path, expects ".bmp", ".png" or ".jpg" formats.<br/>
* When set to "Single", the node will expect a path to a single file.<br/>
* When set to "Batch", the node will take a path to a folder containing multiple files.<br/>
* When "Batch" mode is used the system will iterate through the contents of the folder at each generation step, looping back to the start when all files have been used.

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191110864-74a7c2d5-f023-480c-96cb-c96b8962bcc8.png)|![image](https://user-images.githubusercontent.com/32553821/191711741-e895e764-64c0-4c8f-b8d4-348c6452a0a7.png)|

### Mesh Input
Provides Mesh inputs via the provided file path, expects ".obj" or ".fbx" formats.<br/>
* When set to "Single", the node will expect a path to a single file.<br/>
* When set to "Batch", the node will take a path to a folder containing multiple files.<br/>
* When "Batch" mode is used the system will iterate through the contents of the folder at each generation step, looping back to the start when all files have been used.

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191112928-cd67ac66-6f9c-45ad-8559-a3b37e93fe2c.png)|![image](https://user-images.githubusercontent.com/32553821/191713611-1300467f-477a-47e1-a779-f1a31a930a00.png)|


### Textured Mesh Input
Provides Textured Mesh inputs via the provided file path, expects ".fbx" format or Unity prefabs.<br/>
* When set to "Single", the node will expect a path to a single file.<br/>
* When set to "Batch", the node will take a path to a folder containing multiple files.<br/>
* When "Batch" mode is used the system will iterate through the contents of the folder at each generation step, looping back to the start when all files have been used.

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191113357-69b9bbda-1401-44f8-ac59-0d97ae6e5233.png)|![image](https://user-images.githubusercontent.com/32553821/191713890-5f271fde-cbbb-4634-b0df-cb52391c51ff.png)|



### Text Input
Provides Text inputs via the provided file path, expects ".txt" format.<br/>
* When set to "Single", the node will expect a path to a single file.<br/>
* When set to "Batch", the node will take a path to a folder containing multiple files.<br/>
* When "Batch" mode is used the system will iterate through the contents of the folder at each generation step, looping back to the start when all files have been used.<br/>
* When set to "Plain-text", input is provided via a text box within the node itself.

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191113218-df7db0ae-4856-4144-b380-35ecf5dc16af.png)|![image](https://user-images.githubusercontent.com/32553821/191714184-c9d4274b-3baa-49e5-ae20-8c5ffc82648d.png)|


### Number Input
Provides a number input.<br/>
* When set to "Provide Value", the node will always output the value provided.<br/>
* When set to "Randomised", the node will output random values between the minimum and maximum values provided.<br/>

| Graph view | Inspector view |
| ---------- | -------------- |
|![image](https://user-images.githubusercontent.com/32553821/191223436-c40f3a6e-9796-4cf7-b408-11f6516d52ea.png)|![image](https://user-images.githubusercontent.com/32553821/191714321-8c1d1fce-d166-41da-afc2-cc83480e5dbd.png)|

