### Organisation

Team 1 Gitter Channel [here](https://gitter.im/privML/Group-1 "Team 1 Gitter Channel")

"Daily" Scrum Meetings every Tuesday at 9:00 AM [here](https://fu-berlin.webex.com/fu-berlin/j.php?MTID=mc072a8eeeacbdcbd9971e7a8a63364f3) and every Thursday at 12:00 PM [here](https://fu-berlin.webex.com/fu-berlin/j.php?MTID=m05cbdbcca1d18626472f8c0a41273a87)

Sprint Review & Planning every even calendar week on Wednesday at 12:00 PM [here](https://fu-berlin.webex.com/fu-berlin/j.php?MTID=m08efac92580ffa62f05024b0b2875ee2)

### Literature (Papers)
- [1] Explanation & Definitions of the Privacy Risk Score: [Systematic Evaluation of Privacy Risks of Machine Learning Models](https://arxiv.org/pdf/2003.10595.pdf "Systematic Evaluation of Privacy Risks of Machine Learning Models")
- [2] Explanation & Definitions of the Differential Training Privacy (DTP), an empirical metric to estimate the privacy risk: [Towards Measuring Membership Privacy](https://arxiv.org/pdf/1712.09136.pdf)
- [3] Effective blackbox MIA's & How do MIAs work in general: [Membership inference attacks against machine learning models](https://arxiv.org/pdf/1610.05820.pdf)
- [4] Explanation & Definitions of the Label-Only Membership Inference Attacks: [Label-Only Membership Inference Attacks](https://arxiv.org/pdf/2007.14321.pdf)

### Implementations of Literature (Papers)

- [1] [inspire-group](https://github.com/inspire-group/membership-inference-evaluation/blob/master/privacy_risk_score_utils.py)
- [1] [tensorflow](https://github.com/tensorflow/privacy/tree/master/tensorflow_privacy/privacy/membership_inference_attack/membership_inference_attack.py)
- [2] [adversarial-robustness-toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox/tree/main/art/metrics/privacy/membership_leakage.py)
- [4] [adversarial-robustness-toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox/blob/main/art/attacks/inference/membership_inference/label_only_gap_attack.py)
- [4] [adversarial-robustness-toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox/blob/main/art/attacks/inference/membership_inference/label_only_boundary_distance.py)

### Dependencies

- [ART Repository](https://github.com/Trusted-AI/adversarial-robustness-toolbox "ART Repository")
- [ART Documentation](https://adversarial-robustness-toolbox.readthedocs.io/en/stable/ "ART Documentation")

### Helpful Code Examples & Tutorials

- [Running membership inference attacks on the Nursery data](https://github.com/Trusted-AI/adversarial-robustness-toolbox/blob/main/notebooks/attack_membership_inference.ipynb)
- [Python virtual environments tutorial](https://realpython.com/python-virtual-environments-a-primer/)
- [TensorFlow notebook with examples of the use of the membership_probability (i.e. the privacy risk score)](https://github.com/tensorflow/privacy/blob/master/tensorflow_privacy/privacy/membership_inference_attack/codelabs/membership_probability_codelab.ipynb)
- [TensorFlow notebook with examples of the use of MIAs (i.e. the privacy risk score)](https://github.com/tensorflow/privacy/blob/master/tensorflow_privacy/privacy/membership_inference_attack/codelabs/codelab.ipynb)
- [Blogpost by Franziska explainging MIAs with tf privacy](https://franziska-boenisch.de/posts/2021/01/membership-inference/)

### Similar Projects (with helpful Code snippets)

- [ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter "ML Privacy Meter")
- [Tensorflow Privacy (MIA)](https://github.com/tensorflow/privacy/tree/master/tensorflow_privacy/privacy/membership_inference_attack "Tensorflow Privacy (MIA)")





