## Introduction

Scripts are .yaml files used by taskZen to automate tasks. This page will walk you through on how to create your own script from scratch.
This page will be using vim to create them. Though, you can use any text editor you'd like.

Scripts are located in "~/.config/taskZen/". Create a .yaml file here and open it.

`vim exampleScript.yaml`

## Writing the header

The header of the file is the top most part. Here you will define its properties.

The first thing you will need to set is the `name`. For this script the name will be `exampleScript`.

`name: exampleScript`

_Note that allthough you can use spaces, you wont be able to execute the script if you do so._

***

The next thing to set is the `speed`. The speed it the time between instructions in ms. We will be using the value 100.

`speed: 100`

***

Now follows the most important part. `keys`. Here you define what keys your script will be using. A key is basically just a button. For example `KEY_A` corresponds to the "A" key on your keyboard. For our script we will be using the A and B key, aswell as the BTN_MOUSE key. This means our key section will look like this:
```
keys:
  - KEY_A
  - KEY_B
  - BTN_MOUSE
```

_Note that at least one entry is required, even if it will not be used._
***

Now the last part of the header. The `screen` section. Here goes the width and height of your screens. This is used for absolute mouse positioning. For 1 single 1920x1080 display this section would look like this:
```
screen:
  width: 1920
  height: 1080
```
This is what we will be using here.
If you have multiple screens next to each other their resolution will sum up. For example for 2 1920x1080 displays next to each other it would look like this:
```
screen:
  width: 3840
  height: 1080
```
_Note that this is the only optional section in the header. If not set, it will default to 1920x1080._