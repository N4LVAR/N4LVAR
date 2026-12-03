<img src="https://raw.githubusercontent.com/N4LVAR/N4LVAR/main/assets/n4lvar-banner.png" width="100%" alt="N4LVAR — web development and machine learning. An illustrated developer works at a laptop above a city at dusk.">

[Featured project](#dynamic-pricing-engine) · [Tech stack](#tech-stack) · [GitHub activity](https://github.com/N4LVAR#js-contribution-activity-description)

I’m **N4LVAR**. I like building the part of a machine learning project that people can actually try. My work connects Python models to web interfaces where changing one input lets you explore a different outcome.

## Dynamic Pricing Engine

**How much might a shopper spend on a winter coat?** My app estimates a purchase amount from 17 details about a shopper and an item. Change the discount or the shopper’s purchase history, submit the form again, and compare the estimates.

<img src="https://raw.githubusercontent.com/N4LVAR/N4LVAR/main/assets/prediction-flow.svg" width="100%" alt="The React form sends shopping details to a Django API. An XGBoost model makes a prediction, and the app displays the estimated purchase amount.">

The training script holds out 20% of the data for evaluation. It saves the encoder and regressor together so the API applies the same transformations at prediction time. The result appears in US dollars alongside a rupee conversion at a fixed rate.

[Explore the repository ↗](https://github.com/N4LVAR/dynamic-pricing-engine) · [Read the training script](https://github.com/N4LVAR/dynamic-pricing-engine/blob/main/backend/train_model.py) · [Inspect the prediction endpoint](https://github.com/N4LVAR/dynamic-pricing-engine/blob/main/backend/pricing/views.py)

## Tech stack

| Layer | Tools | See it in the project |
| --- | --- | --- |
| Interface | React, JavaScript, CSS, Vite | [The form and results panel](https://github.com/N4LVAR/dynamic-pricing-engine/blob/main/frontend/src/App.jsx) |
| API | Python, Django REST Framework, pandas | [From a JSON request to a model input](https://github.com/N4LVAR/dynamic-pricing-engine/blob/main/backend/pricing/views.py) |
| Model | scikit-learn, XGBoost, joblib | [Preprocessing, training, and evaluation](https://github.com/N4LVAR/dynamic-pricing-engine/blob/main/backend/train_model.py) |

### Languages in the featured project

[<img src="https://raw.githubusercontent.com/N4LVAR/N4LVAR/main/assets/language-mix.svg" width="100%" alt="GitHub language breakdown for Dynamic Pricing Engine at commit a25e687: JavaScript 41.4%, Python 31.2%, CSS 26.3%, HTML 1.1%.">](https://github.com/N4LVAR/dynamic-pricing-engine/tree/a25e6877c4a00422201c7ea12f7db8f487684767)

[Browse my repositories](https://github.com/N4LVAR?tab=repositories) · [See the project’s commit history](https://github.com/N4LVAR/dynamic-pricing-engine/commits/main/)
