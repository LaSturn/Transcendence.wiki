## introduction

The advantage of the phaser game framework is that it packs a lot of quality of life implementation.
The canvas creation is one, the game objects creation, game objects movements, collision handling, and much more.

## Usage

In the case of the offline game, this is very helpful to rely on the already implemented controls and collision handler.
However, in the case of the online play, this can't be used to its full extend, because of the cheating potential. The client can't be the source of truth.

## Solving the anti-cheat issue

Code for movement, collision and scoring is fully implemented server-side.
That being said, Phaser remains helpful for the objects creation, the game canvas settings and scaling.

## Responsiveness

Phaser is of great help to keep the interface responsive. It scales objects to keep their relative sizes. Meaning that the server does not need to adjust the computation values depending on the client's screen size. Phaser handles the scaling accordingly.

Phaser also handles touch screen natively. This simplifies implementation and responsiveness client-side.

On a mobile screen, we could simply add buttons on the side and tie their event listener to the control paddle function.

```js
const upButton = document.getElementById("up-button");

if (!(upButton instanceof HTMLButtonElement)) {
  throw new Error("Missing #up-button");
}

const setUp = (pressed: boolean) => {
  // solo vs AI => controlPaddle(paddle, upKey: 1, downKey: 0)
  cursors.up.isDown = true;
};

upButton.addEventListener("pointerdown", (event) => {
  event.preventDefault();
  upButton.setPointerCapture(event.pointerId);
  setUp(true);
});

const releaseUp = () => setUp(false);

upButton.addEventListener("pointerup", releaseLeft);
upButton.addEventListener("pointercancel", releaseLeft);
upButton.addEventListener("lostpointercapture", releaseLeft);
```

## Documentation

- https://rexrainbow.github.io/phaser3-rex-notes/docs/site/touchevents/#single-touch
- https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerdown_event