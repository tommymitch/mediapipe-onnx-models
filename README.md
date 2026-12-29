# MediaPipe models in ONNX format

Google's [MediaPipe](https://github.com/google-ai-edge/mediapipe) hand, gesture, body and face models, converted from TensorFlow Lite to ONNX for [WebcamPoseToOsc](https://github.com/tommymitch/WebcamPoseToOsc). This is not an official Google repository.

| File | Purpose | SHA256 |
|---|---|---|
| `hand_detector.onnx` | finds palms in an image | `43a4b5c073fa8c4be7545070d45e68af54617b48361a1b32ad41959bfe0a73e1` |
| `hand_landmarks_detector.onnx` | 21 landmarks of one hand | `bb89672bff70f50d27e88a082dd6374561203282364df8829aab659877de12eb` |
| `gesture_embedder.onnx` | gestures, first stage | `4ac1c3c8929aaac11a8773b5625ec8d5f4f634d6105c6d6a29c32d3518de07be` |
| `canned_gesture_classifier.onnx` | gestures, second stage | `5afe753623ddc8a66262116b2f438e70b7b7619847a181b1cd7118b6fbdc8b80` |
| `pose_detector.onnx` | finds people in an image | `b9f5566d2ebc0a32b958639186dbe17b06813425b70e3539a6d5de41e986849e` |
| `pose_landmarks_detector.onnx` | 33 landmarks of one body | `9caff189058bee660d2970f89c70ab95d0edaa7a30ed53af8809661272664966` |
| `face_detector.onnx` | finds faces in an image, short range | `0f6cb034d98a3349e316cadb29d26e04699f5808b361417c40ddcde0fa655788` |
| `face_landmarks_detector.onnx` | 478 landmarks of one face | `2ca9b7453e4dd7ff3db0e282096e273f1a0ae9233a2b380607a19fd79a9d6c28` |
| `face_blendshapes.onnx` | 52 facial expression values, from the landmarks | `91b36de2c5ef7494b43dacee38e84da33784eb7f3575b0739e65d44a3fe327a7` |

They come from Google's bundles, all float16, version 1:

- hands and gestures: [`gesture_recognizer.task`](https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task)
- body: [`pose_landmarker_full.task`](https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_full/float16/1/pose_landmarker_full.task)
- face: [`face_landmarker.task`](https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task)

They were converted with [`convert_models.py`](https://github.com/tommymitch/WebcamPoseToOsc/blob/main/scripts/convert_models.py), which compares every converted model with the original on random inputs. The outputs differ by less than 0.1% for the body landmarks and less than 0.001% for the others.

## Licence

[Apache 2.0](LICENSE), as the originals; see [NOTICE](NOTICE). The [hand tracking model card](https://storage.googleapis.com/mediapipe-assets/Model%20Card%20Hand%20Tracking%20(Lite_Full)%20with%20Fairness%20Oct%202021.pdf) states this licence, as do those for the [body](https://storage.googleapis.com/mediapipe-assets/Model%20Card%20BlazePose%20GHUM%203D.pdf), [face detector](https://storage.googleapis.com/mediapipe-assets/MediaPipe%20BlazeFace%20Model%20Card%20(Short%20Range).pdf), [face landmarks](https://storage.googleapis.com/mediapipe-assets/Model%20Card%20MediaPipe%20Face%20Mesh%20V2.pdf) and [face expressions](https://storage.googleapis.com/mediapipe-assets/Model%20Card%20Blendshape%20V2.pdf). The [gesture model card](https://storage.googleapis.com/mediapipe-assets/gesture_recognizer/model_card_hand_gesture_classification_with_faireness_2022.pdf) names none, but a MediaPipe collaborator says that the models are Apache 2.0 unless otherwise noted ([issue 6355](https://github.com/google-ai-edge/mediapipe/issues/6355)).

The model cards describe the intended uses and limits. The models are not meant for life-critical decisions, surveillance or identity recognition.
