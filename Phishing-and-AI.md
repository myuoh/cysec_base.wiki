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

The most commonly used detection method is still blocklists of known malicious URLs

PhishTank is an example of a publicly available database where users can submit and verify suspected phishing sites

### Limitations of blocklists
- newly created phishing sites might not yet be on a blocklist
- blocklists need to be continuously updated
- detectio is reactive rather than predictive
- a phishing site can already have claimed victims before being added to a blocklist

## 3. Reference-based detection (visual similarity)

Reference-based detectors work on the assumption that phishing sites often try to imitate well known brands while being hosted under a different domain

### How reference-based detection works
1. detector extracts visual elements from a page (e.g. a logo)
2. the visual elements are compared to those of known brands in a reference list
3. if a match is found, the detector compares the domain of the page to the legitimate domain of the brand
4. if domains match, the page is classified as benign
5. if the domains don't match, the webpage is classified as phishing
6. if no brand is recognized, the page is treated as unknown to minimize false positives 

Deep learning can be used to perform the visual comparison efficiently

### Limitations of reference-based detection
- only provides protection for brands in a reference list
- prioritizing a low false positive rate can increase number of false negatives
- depends on the detector being able to recognize the visual elements of the page

## 4. Evading phishing detectors

Phishing sites generally have a short lifespan as the quickly become ineffective once detected and blocklisted

Because of this, attackers favour cheap and simple methods rather than investing large amounts of resources and time into individual sites

### Evading feature-based detectors examples

#### Changing the URL

https://www.63y3hfh-fj39f30-f30if0f-f392.weebly.com/  changed to https://www.legitimate123.weebly.com/

Shortening the URL to make it look more legitimate

#### Changing the HTML

Using perturbation to fool the security filters and ML detectors while still looking normal to a human 


### Evading logo-based detectors

Adversarial logos are modified versions of legitimate logos that expose weaknesses in ML-based logo recognition

Humans and ML models do not necessarily interpret visual info in the same way, so a logo that looks fine to humans may not be recognised by the machine

Reference-based detectors are particularly vulnerable to this because they are designed to minimize false positives

### Generative Adversarial Perturbations (GAP)

GAP is an ML-based method inspired by Generative Adversarial Networks (GANs) that generates adversarial perturbations

The research demonstrates that small visual differences can have a significant effect on the predictions of logo discriminators

### Findings from the GAP research
- logo discriminators are vulnerable to adversarial examples
- the effectiveness of adversarial examples varies between model architectures
- vision Transformers (ViT) showed greater robustness in the blind-attacker experiments
- fooling an individual logo discriminator does not necessarily mean that the entire phishing detection system has been defeated

## 6. LogoMorph and diffusion models

LogoMorph is an adversarial ML method that uses diffusion models to generate modified logos while preserving their original semantics (meaning and brand identity)

Unlike the earlier GAP research, LogoMorph was evaluated against entire phishing detection systems rather than just individual logo discriminators

### Findings from the LogoMorph research
- adversarial logos can cause entire phishing detection systems to incorrectly classify webpages as benign
- adversarial examples can be transferable between different detection systems
- both PhishIntention and PhishPedia were shown to be vulnerable
- high detection accuracy under normal conditions does not necessarily indicate robustness against adversarial inputs

## 7. The human factor in phishing

The ultimate target of a phishing attack is a human, not a phishing detection system

There is a gap between technical adversarial ML research and research involving human users


### Typical workflow of technical research
1. propose an attack.
2. develop an ML model trained on a benchmark dataset.
3. demonstrate that the attack can deceive the ML model.

### Problems with technical research
- often focuses on whether an attack can deceive an ML model.
- often uses self-developed models trained on benchmark datasets rather than operational systems.
- does not necessarily consider whether the adversarial webpage would also deceive a human.

### Typical workflow of user studies
1. create or collect phishing samples.
2. create a questionnaire and ask users to identify phishing samples.
3. draw conclusions based on the results.

### Problems with user studies
- often focuses exclusively on whether humans can identify phishing websites.
- does not necessarily consider whether the websites would have already been blocked by automated detectors.

Ideally, technical research and human user studies should be combined to determine whether an attack is effective against both machines and humans.

## 8. LogoMorph user study

A study involving 150 participants was conducted to determine whether adversarial webpages that evaded PhishIntention could also deceive humans.

Participants were asked to distinguish between phishing and benign webpages, with half of the webpages being benign.

The study compared webpages with original logos to webpages with adversarial logos generated using LogoMorph.

### Results of the user study
- participants appeared to be slightly better at recognizing adversarial phishing webpages.
- the logo was the only element modified between the original and adversarial versions.
- despite this, participants frequently attributed their decisions to elements unrelated to the logo.
- only 23% of participants who correctly identified a phishing webpage mentioned the logo in their reasoning.

This suggests that humans are not necessarily aware of which visual elements influence their decisions.

## 9. Delayed rendering

Visual phishing detectors depend on obtaining an accurate visual representation (screenshot) of a webpage.

Many visual phishing detection systems do not adequately consider when the screenshot is captured during the rendering of a webpage.

### Delayed rendering attacks

Delayed rendering exploits the difference between the visual representation captured by a detector and the webpage eventually presented to a human user.

The research considered visual effects such as:
- pixelation effects
- curtain effects
- combinations of visual effects

### Findings from the delayed rendering research
- even state of the art visual phishing detectors are vulnerable to simple, low-cost rendering-related attacks.
- approximately 70% of the adversarial webpages were trusted by participants.
- in a study involving 247 participants, users appeared to notice the attacks when webpages took 4 seconds to render.

This demonstrates that visual phishing detection depends not only on what is captured but also on when it is captured.

## 10. Comparison of detection methods

| Detection method | How it works | Main limitation |
| --- | --- | --- |
| Blocklist based | Compares URLs against a list of known malicious URLs | Cannot reliably detect previously unknown phishing URLs |
| Feature-based | Analyses features such as URL, HTML and reputation | Resource intensive and vulnerable to feature manipulation |
| Reference-based | Compares visual elements and domains against known brands | Limited to brands in the reference list |
| Logo-based | Uses ML to recognise brand logos and identify domain mismatches | Vulnerable to adversarial logos |
| Screenshot-based | Analyses the visual representation of a webpage | Depends on when and how the screenshot is captured |

## Summary
- blocklists remain the most commonly used detection method
- https does not guarantee that a webpage is benign
- ML-based phishing detection can be very accurate but aren't perfect
- feature-based detectors can be very resource intensive
- reference-based detectors are limited by their reference list
- minimizing false positives can come at the cost of increasing false negatives
- simple and inexpensive attacks can be effective against sophisticated ML systems
- machine learning can be used both to detect phishing websites and evade them
- adversarial examples can be transferred between different ML models
- high detection accuracy doesn't necessarily mean high robustness
- successful phishing attacks must deceive humans, not just automated detection systems

## Further Studies (Q&A)

 - Reference-based detectors flag "no match" as benign. How do real anti-phishing systems close that gap with other signals (URL reputation, domain age, certs)?

 - Real anti-phishing systems don't rely on logo-matching alone, they layer in domain/URL reputation, certificate transparency and cert age, DOM/HTML structural similarity (not just the logo image), hosting infrastructure reputation, and behavioral signals like suspicious redirect chains or credential-harvesting form patterns. A site can get flagged even with zero brand match if enough of these other signals trip.

LogoMorph defeats detection with minimal, diffusion-generated logo changes. Can adversarially-robust classifiers realistically keep up, or does the arms race favor the attacker?

- The arms race generally favors the attacker: defenders have to anticipate unknown future perturbations, while an attacker only needs one working evasion. Adversarial training helps against known attack patterns but doesn't generalize well to novel generative techniques (like diffusion-based logo tweaks). Shifting detection away from pure visual matching toward the multi-signal approach above is more durable than trying to out-robust the classifier itself.
