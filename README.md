# WasteWise: AI Waste Classifier

**Know which bin it goes in.** Upload a photo of a waste item and WasteWise tells you what it is (paper, plastic, metal, glass, cardboard, organic or general trash) and how to dispose of it.

Built for the hackathon problem statement **"AI-Based Waste Classification"**: people often struggle to identify the correct waste category for disposal.

**Live demo:**  https://whimsydiksha.github.io/wastewise/
**Demo video:** https://youtu.be/NaQkB9ymDMc

---

## What it does

- Classifies an uploaded photo into 7 classes: cardboard, glass, metal, paper, plastic, trash and organic.
- Shows the prediction with a confidence percentage, plus bars for every class.
- Gives a short **disposal tip** and bin type (wet, dry or general waste).
- Says **"Not sure"** instead of guessing when the model's confidence is low.
- Has a **feedback loop**: users mark a prediction as right or wrong, and wrong predictions can be saved as labelled photos to retrain the model.

## How it works

1. **Data:** the Kaggle *Garbage Classification* dataset (2,527 images, 6 classes) plus an organic-waste image set from Kaggle.
2. **Model:** an image classifier trained with Google Teachable Machine, which fine-tunes a pretrained MobileNet network (transfer learning) on our waste photos.
3. **App:** a single web page (`index.html`) that loads the trained model in the browser with TensorFlow.js. Nothing is uploaded to a server, so photos stay on the user's device.
4. **Feedback:** users can confirm or correct each prediction. Corrected photos download with the right class in the file name, ready to be added to the training data.

## Try it

**Online:** open the live demo link above.

**On your computer:**
1. Download `index.html` from this repository.
2. Double-click it to open it in your browser (you need an internet connection, because the model is loaded from Teachable Machine's hosting).
3. Wait for "Model ready", then choose a photo. You can use the pictures in `sample-images/`.

## Results and limitations

In a small informal test, the model got **4 out of 5** photos right. The mistake was a paper photo predicted as plastic. Five photos is a very small test, so treat this as an early indication and not as a measured accuracy.

Known limits:
- Works best with **one item on a plain background**. Crowded scenes (for example, many bottles floating in water) are often misclassified.
- **Glossy or coloured paper** can be confused with plastic, and plastic with metal.
- The training data comes from clean dataset photos, so real-world photos can be harder.
- Retraining with corrected photos is done by hand.
- Bin rules differ by city, so the disposal tips are general guidance.

## Future work

- Test on a larger set of real-world photos and report accuracy per class.
- Collect corrected photos automatically with a small backend (for example Firebase or Supabase), with user consent.
- Detect several items in one photo with an object-detection model.
- Local bin rules by city and a mobile-friendly camera mode.

## Project structure

```
ai-waste-classifier/
├── README.md
├── index.html          the WasteWise app
├── sample-images/      photos to try the app with
└── docs/               technical note, idea slides, screenshots

```

## Model

Trained model (TensorFlow.js export): https://teachablemachine.withgoogle.com/models/T5_3HTt3l/

## Credits

- Kaggle *Garbage Classification* dataset and an organic-waste image set from Kaggle
- Google Teachable Machine
- TensorFlow.js

## Author

Diksha Tayade, 3rd Year, MCT's Rajiv Gandhi Institute of Technology.
