# MediaPipe models in ONNX format

Google's [MediaPipe](https://github.com/google-ai-edge/mediapipe) hand tracking and gesture models, converted from TensorFlow Lite to ONNX for [WebcamPoseToOsc](https://github.com/tommymitch/WebcamPoseToOsc). This is not an official Google repository.

| File | Purpose | SHA256 |
|---|---|---|
| `hand_detector.onnx` | finds palms in an image | `43a4b5c073fa8c4be7545070d45e68af54617b48361a1b32ad41959bfe0a73e1` |
| `hand_landmarks_detector.onnx` | 21 landmarks of one hand | `bb89672bff70f50d27e88a082dd6374561203282364df8829aab659877de12eb` |
| `gesture_embedder.onnx` | gestures, first stage | `4ac1c3c8929aaac11a8773b5625ec8d5f4f634d6105c6d6a29c32d3518de07be` |
| `canned_gesture_classifier.onnx` | gestures, second stage | `5afe753623ddc8a66262116b2f438e70b7b7619847a181b1cd7118b6fbdc8b80` |

All four come from Google's [`gesture_recognizer.task`](https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task) (float16, version 1). They were converted with [`convert_models.py`](https://github.com/tommymitch/WebcamPoseToOsc/blob/main/scripts/convert_models.py), which compares every converted model with the original: the outputs differ by less than 0.001% on random inputs.

## Licence

[Apache 2.0](LICENSE), as the originals; see [NOTICE](NOTICE). The [hand tracking model card](https://storage.googleapis.com/mediapipe-assets/Model%20Card%20Hand%20Tracking%20(Lite_Full)%20with%20Fairness%20Oct%202021.pdf) states this licence. The [gesture model card](https://storage.googleapis.com/mediapipe-assets/gesture_recognizer/model_card_hand_gesture_classification_with_faireness_2022.pdf) names none, but a MediaPipe collaborator says that the models are Apache 2.0 unless otherwise noted ([issue 6355](https://github.com/google-ai-edge/mediapipe/issues/6355)).

The model cards describe the intended uses and limits. The models are not meant for life-critical decisions, surveillance or identity recognition.
