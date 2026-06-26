# 👶🧓 Age Detection using Deep Learning in OpenCV

This repository presents a deep learning-based solution to **predict the age group of a person from facial images** using a pretrained convolutional neural network (CNN) and OpenCV's deep learning module (`dnn`). The model is capable of estimating age in real-time from webcam or static images.


## 🎯 Objective

The goal of this project is to **detect human faces** in an image or video stream and **classify their age group** using a CNN-based age classification model. It can be applied in domains like user analytics, content recommendation, smart advertising, and security.


## 🧠 Approach

This project uses **pretrained deep learning models** (`.caffemodel`) trained on a large dataset of annotated facial images. OpenCV's `dnn` module is used for both face detection and age prediction.


## 📁 Age Groups Predicted

The model classifies detected faces into the following **age buckets**:

* (0–2)
* (4–6)
* (8–12)
* (15–20)
* (25–32)
* (38–43)
* (48–53)
* (60–100)


## 🛠️ Tech Stack

* **Language**: Python
* **Libraries**: OpenCV, NumPy
* **Model Format**: Caffe (`.prototxt` + `.caffemodel`)
* **Deep Learning**: Pretrained CNN
* **Execution**: Real-time webcam stream or image input


## 📦 Folder Structure

```
├── models/
│   ├── age_deploy.prototxt
│   ├── age_net.caffemodel
│   ├── face_detector.caffemodel
│   └── face_deploy.prototxt
├── images/
│   └── sample_face.jpg
├── age_detector.py
├── README.md
```


## 🚀 How It Works

1. **Face Detection**: Detects faces using OpenCV’s pretrained DNN face detector.
2. **Face Cropping**: Extracts face regions from the input.
3. **Age Prediction**: Feeds face into the age classification CNN to estimate age group.
4. **Annotation**: Displays the result on image/video with bounding box and age group label.


## ▶️ Run the Code

**Install dependencies:**

```bash
pip install opencv-python
```

**Run on an image:**

```bash
python age_detector.py --image images/sample_face.jpg
```

**Run with webcam:**

```bash
python age_detector.py --webcam
```


## 📊 Example Output

![example](images/sample_output.jpg)


## 📌 Limitations

* Works best on frontal face images with good lighting
* Accuracy may vary for extreme angles or occlusions
* Outputs age *range*, not exact age


## 🔮 Future Improvements

* Switch to more robust models (e.g., TensorFlow, ONNX, or BLOB formats)
* Combine with gender and emotion detection
* Deploy as a web app using Flask or Streamlit


## 🤝 Contributions

Feel free to fork the repo, improve the model, or expand it with additional features. Pull requests are welcome!


## 📜 License

This project is licensed under the MIT License. See `LICENSE` for details.


