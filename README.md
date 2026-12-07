# W-state-assisted bidirectional semi-quantum secure communication

Experiment code and supporting data for *W-State-Assisted Bidirectional Semi-Quantum Secure Communication with Explicit Key and Authentication Costs* (PHYSSCR-159183). The package follows the English manuscript dated 5 December 2026.

[Download the experiment package](PHYSSCR-159183_Current_Experiments.zip). Extract the archive and open the directory containing `reproduce.py`. With Python 3.12, run

```sh
python -m pip install -r requirements-offline.txt
python reproduce.py
```

The offline workflow checks file hashes, analyzes the recorded IBM hardware counts, reproduces the manuscript figures and verifies the table outputs. It requires no IBM account. The archive includes an experiment guide (`EXPERIMENTS.md`), instructions for optional reruns, original measurement records and numerical trial data.

SHA-256 of the downloadable ZIP: `ef06b9910a34cb0c7fa8536e7725927bc2727186c2281e749b2033794884a3ad`.