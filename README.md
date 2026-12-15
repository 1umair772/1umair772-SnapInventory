# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** 
   https://1umair772-snapinventory.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   When I raised the confidence threshold from 0.35 to 0.40, the detected objects dropped from 10 across 5 categories down to 3 across 3 categories. This happened because the higher threshold filtered out lower-confidence detections, leaving only one TV, one chair, and one potted plant.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   This behavior is controlled by the filter_predictions(predictions, threshold) function in inventory.py. It loops through the model's predictions and keeps only the items whose confidence score is greater than or equal to the slider's threshold value.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   If the threshold is set too low, the app picks up wrong guesses and adds extra items to the inventory that aren't even there. If it's set too high, it ends up ignoring actual items just because the model wasn't super confident about them, like how all 10 office items disappeared at 0.50.
