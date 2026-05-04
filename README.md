# recheio-recommender-systems

## Description

This project focuses on increasing sales performance through personalized product recommendations based on customer purchasing behavior. By suggesting relevant items during the buying process, the system enhances cross-selling opportunities and improves the overall customer experience across multiple sales channels.

Two complementary recommendation strategies were developed to support different stages of the purchasing journey at Recheio:
* **Smart Basket**: Provides real-time recommendations based on the current shopping basket
* **Did You Forget**: Suggests frequently purchased or potentially missed items to reduce incomplete purchases

The system is built as an **implicit feedback recommender system**, where user preferences are inferred from behavioral data rather than explicit ratings. Customer–product interactions and purchase frequency are used to model preferences and generate recommendations.

To improve performance and robustness, the solution leverages an **ensemble of recommendation algorithms**, combining different approaches to better capture purchasing patterns.

---

## Features

* Personalized product recommendations based on purchase history
* Real-time basket-based suggestion system (Smart Basket)
* Post-selection recommendation system (Did You Forget)
* Implicit feedback modeling using transactional data
* Ensemble approach combining multiple recommender techniques
* Scalable design for integration across multiple sales channels

---

## Tech Stack

* Python
* Pandas & NumPy (data processing)
* Scikit-learn (modeling utilities)
* Surprise / implicit / lightfm (recommender systems)
* Matplotlib / Seaborn (data visualization)

---

## How It Works

1. **Data Collection**
   Transactional data is used to extract customer–product interactions.

2. **Preprocessing**
   * Data cleaning and filtering
   * Creation of interaction matrices
   * Feature engineering based on purchase frequency

3. **Modeling**
   * Collaborative filtering techniques
   * Association-based methods
   * Ensemble of recommenders to improve accuracy

4. **Recommendation Generation**
   * Smart Basket: dynamic suggestions based on current cart
   * Did You Forget: recommendations based on historical behavior

---

## Results

The recommender system was evaluated using both offline and online strategies.

**Offline Evaluation**
This project focuses on offline evaluation using historical customer–product interactions. Two approaches were applied:

* Standard metrics (e.g., Precision, Recall)
* Real-life simulations to approximate purchasing behavior

**Online Evaluation (Future Work)**
For production, A/B testing is proposed to compare the current system with the new solution. Performance would be measured using real-time metrics such as conversion rate, click-through rate, and average basket value.


## What I Learned

* How to design recommender systems using implicit feedback
* Differences between collaborative filtering and content-based methods
* Importance of feature engineering in transactional data
* Practical challenges in building systems for real-world retail environments
