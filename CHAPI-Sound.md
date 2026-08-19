Custom Health API has its own sound playing system which allows for easier storage of sounds for later use. A CHAPI sound can be onne of the following types:


# Function
Custom Health API calls the function with no variables or return types. Useful for custom checks or for storing multiple sounds.


# Table
A table containing custom data you want to use with your SoundEffect. The table can have any/all of the following data:
`{ Volume: 1.0, FrameDelay: 2, Loop: false, Pitch: 1.0, Pan: 0 }`

See [SFXManager](https://moddingofisaac.com/docs/rep/SFXManager.html#play) for information on each variable.


# Sound Effect
You can also just use a [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) which Custom Health API will play with default arguments.