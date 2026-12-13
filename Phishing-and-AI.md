# Phishing and AI

## 1. ML based detection
Machine learning can be used to train a model to predict with good accuracy whether a website is phishing or benign.

Before a webpage can be analyzed by an ML model, it needs to be preprocessed. Relevant features are extracted from the webpage and passed to a trained model, which classifies the page as either phishing or benign

### Some elements that can mark a phishing webpage are e.g.
- URL of page (long URLs or suspicious subdomains)
- the HTML (pages have many elements hosted under a different domain)
- the reputation of a page (a webpage that has been active for a long time or indexed by Google is likely benign)
- visual similarity (logos, mimicked login page, etc)

### Feature-based detection

Different algorithms can be used for feature-based detection e.g.
- random forest (RF)
- logistic regression (LR)
- convolutional neural networks (CN)

Combining URL-based and HTML-based features can result in better detection rates than using either individually

**Limitation:** feature-based detection can be very resource intensive

## 2. Blocklist based detection