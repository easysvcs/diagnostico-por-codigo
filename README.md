# Diagnóstico por Código — AI explanations of car fault codes in plain Spanish

## Summary

Diagnóstico por Código is a Building AI course project: an AI service by Easy Multiservice (Bronx, New York) that explains OBD-II car fault codes in plain Spanish — likely causes, urgency, and what to check first — as a monthly subscription app.

## 1. Your idea in a nutshell

Diagnóstico por Código ("Diagnosis by Code") is an AI service for drivers and small repair shops. The user types an OBD-II fault code from a car scanner (for example P0300 or P0171), and the service explains, in simple Spanish, what the code means, what the most likely causes are, how serious the problem is, and what to check first. It works as a monthly subscription app, like a streaming service, run by Easy Multiservice, a small vehicle-diagnostics business in the Bronx, New York.

## 2. Background

Modern cars report their problems as codes: short strings like P0420 that only a trained mechanic can interpret. Most drivers — and many small shops — cannot read them. They either ignore the warning light or pay for guesses. I have worked with engines and vehicle electricity for about 25 years, and in my diagnostics work I see the same situation every week: the information exists, but it is written for engineers, in English, and scattered across manuals. The idea is to turn that knowledge into clear explanations in Spanish, the language of most of my customers, so a driver can decide with confidence whether the car needs urgent repair or a simple fix.

## 3. Data and AI techniques

The data is a knowledge base of OBD-II codes (generic P0 codes and manufacturer-specific P1 codes). For each code it stores the official description, the symptoms drivers notice, the most common causes with rough probabilities from repair experience and manuals, the parts involved, and an urgency level.

The AI techniques come straight from this course:

- **Classification and probability:** given a code plus the car's symptoms, the system ranks the likely causes from most to least probable, using the same idea as the Naive Bayes classifier — combining prior experience with new evidence.
- **Nearest neighbor:** when a user describes symptoms without a code, the system finds the most similar past cases and suggests the codes those cars had.
- **Working with text:** users write their problem in their own words, in Spanish, so the system uses bag-of-words / tf-idf style matching to connect their words ("se apaga en los semáforos", "huele a gasolina") with the right codes and explanations.

## 4. How is it used

A driver connects a cheap Bluetooth OBD-II scanner to the car, reads the code with a phone, and types it into the app. In seconds they get: what the code means in plain words, the three most likely causes in order, whether it is safe to keep driving, and what a fair repair should involve. Small shops can use it as a first orientation before they start testing parts. The service is sold as a low-cost monthly subscription so that drivers can check every warning light instead of only the scary ones.

## 5. Challenges

- **A code is not a diagnosis.** The same code can have several causes, so the service must explain probabilities honestly and never promise that one specific part is broken.
- **Data quality.** Manufacturer-specific codes differ between brands, and the knowledge base has to be checked and updated by hand at the start.
- **Trust and language.** The explanations must be simple without being wrong, and in the Spanish my customers actually speak.
- **Safety.** For problems that affect brakes, steering or fire risk, the app must always say clearly: stop and see a mechanic in person.

## 6. What next

Next steps: finish the code database for the most common 200 codes, add symptom-based search, let users save the history of their own car, and add English as a second language. Later, anonymized repair outcomes from real cases could be used to improve the probability estimates of the causes — more data, better predictions, the same lesson as in this course.

## 7. Acknowledgments

Thanks to the University of Helsinki and MinnaLearn for the Elements of AI and Building AI courses, which gave me the concepts used in this project (classification, Bayes' rule, nearest neighbor, and text methods). Thanks also to my customers at Easy Multiservice, whose real questions about warning lights were the original test data for this idea.

*Project by Ray Dungey, Easy Multiservice, Bronx, New York — final project for the Building AI course.*
