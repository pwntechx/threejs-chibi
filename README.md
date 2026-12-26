# Chibi bot: a free 3D model for three.js demos

A ready-to-load 3D character (`chibi.glb`, 1.5 MB) with realistic materials: brushed gold, a glossy visor and a tuxedo body. Use it to try lighting, materials and animation in three.js without making a model first.

**Like it?** Tap ⭐ **Star** at the top of this page. It's free, and it helps other people find it.

<p>
  <img src="preview.png" width="320" alt="The chibi bot rendered with physically based materials">
  <img src="turntable.gif" width="240" alt="The chibi bot turning">
</p>

## Download

Click **`chibi.glb`** above, then **Download raw file**. Or clone the repo.

## Load it in three.js

```js
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
import { RoomEnvironment } from 'three/examples/jsm/environments/RoomEnvironment.js';

renderer.toneMapping = THREE.ACESFilmicToneMapping;
scene.environment = new THREE.PMREMGenerator(renderer).fromScene(new RoomEnvironment(), 0.04).texture;
scene.environmentIntensity = 0.32;

const gltf = await new GLTFLoader().loadAsync('chibi.glb');
scene.add(gltf.scene);
```

The feet sit at y = 0 and the model is about 70 units tall: aim the camera at y ≈ 33 from about 300 units away. It's a static model (no rig); move it in code for idle bobbing, swaying and turning.

## The guide that goes with it

How to make 3D characters in Android apps look real, and keep them smooth on old phones, with measured frame times:
[XDA guide: Realistic 3D characters in your Android app with three.js](https://xdaforums.com/t/guide-realistic-3d-characters-in-your-android-app-with-three-js-and-keep-them-smooth-on-old-phones.4815040/)

<img src="four_looks.png" width="640" alt="The same chibi in four looks: flat, basic light, toon, realistic">

## License

Free to use for learning, testing and demos, including inside your own projects while you build them. Please don't re-upload the file or ship it in a released app; share a link to this page instead. See [LICENSE](LICENSE).

More from Pwn Tech: [github.com/pwntechx](https://github.com/pwntechx), including [Vibrations](https://github.com/pwntechx/Vibrations), a free Android auto clicker that taps by text.
