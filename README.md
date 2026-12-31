# What small JEPA world models fail to see

December 2026

*Updated 31 December 2026: added why LeWM freezes.*

## Summary

In December 2026 I ran a series of small experiments with JEPA world models, on a free Colab GPU and a CPU. A JEPA turns each frame into a list of features and learns to predict the features of the next frame. **In several of the tests, a much simpler rival (copying a frame, plain pixel components, or no image at all) did as well as the model or better.** In others the training loss looked excellent while the model had lost the object I cared about.

I also ran the same kind of checks on a published model, [LeWM](https://arxiv.org/abs/2603.19312). It passed the first one: it predicts where a block will go better than the hand's movements alone reveal. Then I changed the colour of the hand, and its predictions nearly froze: the model finds the hand by its blue colour.

Apart from LeWM, these are my own small networks, and all the scenes are simple, so this note says little about large models. What I'd reuse is the set of checks, because they cost minutes and can save a training run.

## What I found

### Simple rivals that matched the model

| Test | Model | Simple rival |
| --- | --- | --- |
| ContextWorld, grasping a cube (choose 1 of 2) | LeWM, best in the paper: 76.4% | Copying an earlier frame that the test itself provides: 99.6% |
| ContextWorld, portal (choose 1 of 2) | LeWM: 77.9%, DINO-WM: 100% | The same copying: 100% |
| Real photos of toys, "turn by 20°" (choose 1 of 2) | My JEPA: 95% | 128 principal components of the pixels plus a small predictor: 98% |
| Robot inserting a peg: where the peg is 10 steps later, when it moved | Best of my five settings: 1.6 px error | Hand position and actions, no image at all: 0.6 px |

In the portal task, all 512 test trajectories also appear in the training set with different colours. I reported both findings, and [the authors confirmed them](https://github.com/Anguo-star/ContextWorld/issues/1) and plan revised test sets.

The simple rivals don't always win. On three other ContextWorld tasks (motion damping, arm mass and doors) they lost clearly to the best models.

### A published model that sees the block but stops moving it

I took the released LeWM checkpoint for PushT, a task where a round "hand" pushes a block. I asked its prediction where the block would be 10 actions later, only in cases where the block moves. The table shows the median error, in pixels of a 96-pixel frame.

| Test | LeWM's prediction | "The block stays put" |
| --- | --- | --- |
| The authors' recordings, probably seen in training | 0.61 | 7.26 |
| New movements, smooth hand | 2.53 | 8.06 |
| The same movements, light blue hand | 2.73 | 8.06 |
| The same movements, red hand | 8.07 | 8.06 |
| The same movements, orange hand | 7.99 | 8.06 |
| The same movements, green hand | 7.68 | 8.06 |
| The same movements, black hand | 8.23 | 8.06 |

On the authors' recordings, hand position and actions without any image gave 1.36 pixels at best, so LeWM isn't just reading the block off the hand. A small network that was also told the block's true current position reached 0.66, about the same as LeWM. On new movements LeWM held up only partly.

![LeWM's prediction with six hand colours. Top: now. Bottom: the real frame 10 actions later, with the block's true reference point (black ring) and LeWM's prediction of it (pink cross).](hand_colors.png)

With a red, orange, green or black hand the block is still readable from the real frame, within about 1 pixel. The prediction, though, moves the block by only 3–6% of the true distance, against 84% with the original blue hand, and it hardly reacts to the actions.

**Why it freezes: the model finds the hand by its blue colour.** I let a red hand push the block and added a blue copy of the hand off to the side, making the same movements. The model moved the blue copy (98% of its true movement) and left the block standing (1%). With no hand in the picture at all, the block also stands still (1%). A red dot next to the blue hand does no harm (85–87%), so red by itself is not the problem. The model was trained only with a blue hand, so this is a natural shortcut, but neither the loss nor the success rate would show it.

The [stable-worldmodel paper](https://arxiv.org/abs/2605.21800) had already shown that LeWM's planning success on PushT drops when colours change. What I add is where it breaks: for the hand, in the prediction, while the block stays visible. I didn't measure planning. An orange block was a different failure: there the features of the real frame already lost its position (3.34 pixels).

### A low loss that hid a blind model

In a toy game with a moving ball, I put a small sticker on the frame around the scene. It stayed still during each game but sat in a different place in every game. The error in reading the ball's position from the model's features went from about 0.2 to 26 pixels, in three runs out of three. The prediction loss of the blind models was about 1,000 times lower than that of the models that could see. Features that never change are easy to predict.

### A choice of two that hid a miss

In my hidden wind game, a model trained on weak wind was tested on stronger wind. When it chose between two possible futures, it was right 95–98% of the time. When I asked for the ball's position within 3 pixels, the same predictions were right 22–32% of the time. A network trained directly on the ball's position also struggled there (37–42%), so the weak transfer isn't specific to JEPA.

### Light that beat rotation

With the toy photos I also offered a harder choice: the right turn under a different lamp, or the wrong turn under the familiar lamp. My JEPA picked the right turn 20% of the time, and the pixel components 19%. The same network trained directly on the choice reached 98%, so the photos contain the answer. In JEPA training the light never changed within a sequence, which probably explains part of this.

### What helped

On ContextWorld's motion damping task my plain JEPA scored 50%, the same as a coin flip, because it had lost the moving block. An extra loss that asks the model to describe the difference between neighbouring frames raised it to 97% in all three runs. The idea comes from [MotionJEPA](https://arxiv.org/abs/2609.23881). In the sticker game a simplified version of this loss fixed only two runs out of three.

### What didn't work

I tried to predict blindness before training, from the ratio of still detail to motion in the pixels. In my game it missed the pass mark I had set in advance, and only extreme values were informative. On the real photos it was wrong: the ratio said the model would be blind to rotation, and it wasn't.

## Checks I now run before training

1. **Copy.** Score a "model" that repeats the last frame, and one that copies a frame from the history.
2. **Look up.** Find the most similar training example and return its future.
3. **Remove the image.** Predict from actions and the robot's own position only. If that is enough, the test can't show that the model sees the object.
4. **Use plain pixels.** Put the same predictor on top of principal components.
5. **Train the same network directly on the answer.** If it fails too, the test or the code is broken. My first attempt at this failed because of a bug.
6. **Ask for the exact position,** as well as a choice between two options.
7. **Read the object from the features** of a real frame, and then from the predicted features. The loss won't tell you whether it is there, and a model can pass the first and fail the second.
8. **Change one colour.** Repeat the test with the same movements and a different look.

I also try to write down the pass and stop thresholds before the first run. In two of these tests I refined a measure later, including the 3-pixel one.

## Limits, prior work and code

- My networks are small, most results use three training runs, and most scenes are synthetic. The robot result in the first table is one run per setting.
- LeWM is one released model, tested with three position readers. The 3–6% and 84% figures come from one reader. I tried five other hand colours, but tested the cause only with red. The blue decoy was an exact copy of the hand, so I can't say that any blue spot would work. A beige background also hurts the predictions, and I haven't explained that.
- The peg test used frozen DINOv2 features with my own predictor on top, and a separate position reader for each model. With one shared reader the error was 2.6–12.5 px. The other models of mine learned from pixels.
- Blindness in JEPA was described before me: [Sobal et al.](https://arxiv.org/abs/2211.10831), [static collapse](https://arxiv.org/abs/2611.06901), and [LeWM losing small objects](https://arxiv.org/abs/2610.03137). [Kakati](https://arxiv.org/abs/2610.35766) shows training signals improving while the encoder gets worse.
- Data: [ContextWorld](https://arxiv.org/abs/2612.01530) and [SmallNORB](https://cs.nyu.edu/~yann/data/norb-v1.0-small/).
- Code: [hidden wind game](https://github.com/sergiikh/jepa-hidden-wind) and [ContextWorld experiments](https://github.com/sergiikh/jepa-contextworld). The sticker, toy photo and robot code isn't public yet.
