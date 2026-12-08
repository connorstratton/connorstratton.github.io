# Connor Stratton
### Undergraduate at Virginia Tech majoring in Computer Science, minoring in AI, Cybersecurity, and Math
##### Email: connorstratton38@gmail.com
##### LinkedIn: https://www.linkedin.com/in/connor-stratton-781840268/
##### School GitHub: https://github.com/connors75

---

## Projects

### Conformal Prediction for Reliable Exoplanet Classification (2026)

#### Repo: https://github.com/HeavyMoonshine/ECE_4424_Fall_2026_Project

#### Collaborated with: [Pranav Harish](https://github.com/pharish2024S), [Ermuun Boldbaatar](https://github.com/HeavyMoonshine), [Viraj Chawda](https://github.com/flairbop)

Group capstone project for CS4824 Machine Learning at Virginia Tech (note that my contributions are from my school account, [connors75](https://github.com/connors75)). NASA scientists often run into problems when trying to classify legitimate exoplanet activity in light curves from other unrelated solar activity. We explored whether or not we could use a conformal prediction machine learning model to correctly classify these light curves, while also minimizing the need for human hand-off. We compared results against a baseline convolutional neural network, and ran experiments with factors like gaussian noise and more realistic stellar flares to determine a point where conformal prediction would practically outperform a standard CNN.

#### Tools/Skills

- Python
- PyTorch
- Neural Networks
- Conformal Prediction
- [Lightkurve API](https://lightkurve.github.io/lightkurve/)
- [NASA Kepler Dataset](https://exoplanetarchive.ipac.caltech.edu/docs/Kepler_KOI_docs.html)
- NumPy
- Pandas

#### Contributions

- Built and trained the baseline convolutional neural network. The model goes through 3 layers with 16, 32, and 64 respective output channels, with ReLU activation and max pooling after the first 2 layers. A learning rate of 0.001 was used, with a batch size of 32 over 250 training epochs.
- Built and ran initial stellar flare experiments. Injected stellar flares into our testing data, and compared the results on that training set between our CCN baseline and conformal prediction models.

<table style="border: 0; border-collapse: collapse;">
  <tr>
    <td width="50%" align="center" style="border: 0;">
        <img src="./images/exoplanet/exoplanet_loss_curves.png" alt="baseline model loss curves" width="100%">
        <br>
        <p>Baseline CNN loss curves</p>
    </td>
    <td width="50%" align="center" style="border: 0;">
      <img src="./images/exoplanet/exoplanet_baseline_vs_conformal_flare.png" alt="stellar flare initial experiment results" width="100%">
        <br>
        <p>Initial stellar flare experiment results</p>
    </td>
  </tr>
</table>

<br>

---


### Pytorch Sports Image Classifier (2026)

#### Repo: https://github.com/connorstratton/sports_image_classifier

Pytorch project that uses a pre-trained dataset containing images of 100 sports to classify user-uploaded images. Compares performance across fine-tuned, linear probe, and from-scratch models, evaluated misclassifications, and provides a model for users to classify their own images.

#### Tools/Skills

- Python
- PyTorch
- Transfer Learning
- Model Evaluation
- NumPy

#### Demo Image

<div align="center">
    <img src="./images/sports_ml/sports_ml_demo-image.png"
        alt="Model correctly predicting a baseball game"
        width="90%">
    <p>Model correctly classifying a picture I took at a baseball game</p>
</div>

<br>

---

### March Madness Database/Stats (2025)

#### Repo: https://github.com/connorstratton/march_madness_database

Python command line project that allows the user to view information about march madness results. Can view specific team results, past champions, or compare team performances on graphs created with pandas.

**Note**: Only supports data from 2008-2025

#### Tools/Skills

- Python
- SQL (Sqlite)
- Pandas

#### Demo Images

<table style="border: 0; border-collapse: collapse;">
  <tr>
    <td width="50%" align="center" style="border: 0;">
        <img src="./images/mm_db/mm_db_team.png" alt="individual team results showing for Virginia Tech" width="100%">
        <br>
        <p>Single team tournament history</p>
    </td>
    <td width="50%" align="center" style="border: 0;">
        <img src="./images/mm_db/mm_db_graph.png" alt="graph comparing team performances" width="100%">
        <br>
        <p>Output graph comparing team histories</p>
    </td>
  </tr>
</table>

<br>

---

### Machine Learning Rock-Paper-Scissors (2024)

#### Repo: https://github.com/connorstratton/AI_RPS

Project created for a camp I ran at [theCoderSchool](https://www.thecoderschool.com/). Trained a machine learning model through [Teachable Machine](https://teachablemachine.withgoogle.com/) to recognize rock, paper, and scissors hand signs through your webcam to play against the randomly-selecting computer.

#### Tools/Skills

- [Teachable Machine](https://teachablemachine.withgoogle.com/)
- JavaScript
- Python
- Flask
- HTML/CSS

#### Demo Link: https://connorstratton.github.io/AI_RPS/

<br>

---

### Old Projects (Pre-2024)

#### Repo: https://github.com/connorstratton/old_projects

Some small pre-college projects I had fun with wanted to toss into a separate repo.

#### Projects:

- Python turtle DVD logo
    - Used turtle graphics to recreate the classic DVD logo bouncing around the screen; tracks corner collisions
- Python turtle Hokiebird
    - Drew Virginia Tech's Hokiebird logo in turtle graphics; mapped out coordinates for an accurate image.
- Local Golfing HTML site
    - High school HTML/CSS project creating a website desrcibing some local golf courses
- 2024 Virginia Tech Football preview HTML site
    - High school HTML/CSS project previewing Virginia Tech's 2024 football season