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
[ART Repository](https://github.com/Trusted-AI/adversarial-robustness-toolbox "ART Repository")


[ART Documentation](https://adversarial-robustness-toolbox.readthedocs.io/en/stable/ "ART Documentation")

### Helpful Code Examples

[Art Application example #1 (Black Box, Black Box Rule Based)](https://render.githubusercontent.com/view/ipynb?color_mode=light&commit=efcc8a1bb9c4cb801860a3d99fc88164c6d295b6&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f547275737465642d41492f616476657273617269616c2d726f627573746e6573732d746f6f6c626f782f656663633861316262396334636238303138363061336439396663383831363463366432393562362f6e6f7465626f6f6b732f61747461636b5f6d656d626572736869705f696e666572656e63652e6970796e62&nwo=Trusted-AI%2Fadversarial-robustness-toolbox&path=notebooks%2Fattack_membership_inference.ipynb&repository_id=125381318&repository_type=Repository#Black-box-attack "Art Application example (Black Box, Black Box Rule Based)")

### Similar Projects (with helpful Code snippets)

[ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter "ML Privacy Meter")

[Tensorflow Privacy (MIA)](https://github.com/tensorflow/privacy/tree/master/tensorflow_privacy/privacy/membership_inference_attack "Tensorflow Privacy (MIA)")





