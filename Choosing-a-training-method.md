The training process for Stable Diffusion offers a plethora of options, each with their own advantages and disadvantages.
Essentially, most training methods can be utilized to train a singular concept such as a subject or a style, multiple concepts simultaneously, or based on captions (where each training picture is trained for multiple tokens). The choice of training method will ultimately impact the quality and level of difficulty during the training process.
Training involves multiple steps. An important one is finding the right method and tool for your case.

# Safety Note
Be careful when downloading models/checkpoints, you are responsible for taking safety measures for what you choose to download.
Due to the nature of open source software, security risks can occasionally arise. Checkpoints (.ckpt) can be infected with executable code, and while some hosting platforms such as Hugging Face are implementing scanners to help mitigate this potential security risk, always be sure to do your due diligence in regards to where you are getting your models from.
As a safer alternative, you could use the .safetensors format - we strongly recommend that you convert .ckpt to .safetensors.

Links to .safetensors convertors :
[Hugging Face space](https://huggingface.co/spaces/safetensors/convert)
[Extension in Automatic1111](https://github.com/Akegarasu/sd-webui-model-converter)

# Full Fine-Tuning
Everydream is a powerful tool that enables you to create custom datasets, preprocess them, and train Stable Diffusion models with personalized subjects.
This provides a general-purpose fine-tuning codebase for Stable Diffusion models, allowing you to tweak various parameters and settings for your training, such as batch size, learning rate, number of epochs, etc.
Moreover, it supports various types of diffusers, including DDIM, U-Net, and ResNet.

* Difficulty: medium-hard
* Style training: very good quality
* Subject training: very good quality
* GPU cost: very high (16GB or more)

[EveryDream](https://github.com/victorchall/EveryDream2trainer)
[Difference : EveryDream & Dreambooth](https://github.com/victorchall/EveryDream2trainer/blob/main/doc/NOTDREAMBOOTH.md)

# Dreambooth
Dreambooth is a technique that enables you to fine-tune diffusion models by incorporating a custom subject into them.
With Dreambooth, you have the ability to take your own images and train the AI to recognize an object (person, image, or thing, etc.) and then synthesize it wherever you desire.
This process involves updating your entire checkpoint/model and reworking all the weights, by teaching it some new tokens, using new pictures.
It outputs a .ckpt file, or diffusers.

* Difficulty: easy (one subject) to very hard (multiple concepts/styles)
* Style training: very good quality
* Subject training: very good quality
* GPU cost: high (12GB or more)

[Original diffusers library](https://github.com/huggingface/diffusers/tree/main/examples/dreambooth)
[Extension in Automatic1111](https://domain.ext/path)
[ShivamShrirao](https://github.com/ShivamShrirao/diffusers/tree/main/examples/dreambooth)
[TheLastBen](https://github.com/TheLastBen/fast-stable-diffusion)

# LoRA: fine-tuning with a smaller size
LORA is a type of embedding training method, which functions similarly to Dreambooth.
Although it might have slightly lower quality results, it compensates with a much faster training process and smaller file sizes than Dreambooth.
You may also encounter other terminology, like LoHa and LoCon, declinations of the LoRA method.
[More maths details on those here.](https://github.com/KohakuBlueleaf/LyCORIS/blob/lycoris/Algo.md)
Currently, it's regarded as one of the best options available in terms of balancing quality and requirements.

* Difficulty: easy-hard (less chance of destroying the base model)

* Style training: good quality

* Subject training: good quality

* GPU cost: medium (8GB or more)

[Original github](https://github.com/cloneofsimo/lora)
[Diffusers library](https://huggingface.co/docs/diffusers/training/lora)
[Kohya_ss library](https://github.com/kohya-ss/sd-scripts)

# HyperNetwork: additional output conditioning
By utilizing hypernetworks in combination with a model, it becomes feasible to use them with numerous models with only a minimal reduction in quality. Hypernetworks work by driving the standard output towards a specific direction, thus providing more refined results. Although they are quite easy to train and accessible, it may require a significant number of steps to train them effectively.

* Difficulty: easy-medium
* Style training: good quality
* Subject training: medium quality
* GPU cost: medium (8GB or more)
* Integrated in the training tab of Automatic1111

# Textual Inversion: better accessing of the model weights
Textual Inversion is considered the weakest technique as it does not directly modify the model. Nevertheless, multiple instances of Textual Inversion can be utilized concurrently and are only activated when prompted. Additionally, they are lightweight and simple to share.

* Difficulty: easy

* Style training: good quality

* Subject training: medium quality

* GPU cost: medium (8GB or more)

[Diffusers library](https://huggingface.co/docs/diffusers/training/text_inversion)
[Integrated in the training tab of Automatic1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Textual-Inversion)