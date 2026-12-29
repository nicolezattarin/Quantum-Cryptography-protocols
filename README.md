<p align="center">
  <img src="assets/cover.png" alt="Cover: an optical bench with a beam splitter, two detectors and a key" width="100%" />
</p>

# Quantum Cryptography Protocols

Code and results from two laboratory experiments on quantum cryptography. They were part of the course "Quantum Cryptography and Security" at the University of Padova, in the academic year 2021/2022.

| Experiment | Folder | Report |
| --- | --- | --- |
| [Quantum random number generators](#quantum-random-number-generators-qrng) | [`QRNG`](QRNG) | [PDF](QRNG/report.pdf) |
| [Quantum key distribution](#quantum-key-distribution-qkd) | [`QKD`](QKD) | [PDF](QKD/report.pdf) |

The reports explain the theory and discuss the results in detail.

## Quantum random number generators (QRNG)

Quantum measurements can produce numbers that are truly random. We study two kinds of generators, which need different levels of trust in the devices:

- a **trusted** generator, where we trust both the source and the measurement;
- a **source-device-independent** generator, where we do not need to trust the source.

For each one we compute the min-entropy and the guessing probability. We then study how the security depends on the length of the block.

### Data

The raw and cleaned data are on [Google Drive](https://drive.google.com/drive/folders/1Z872z6Zmbru9QIgAJOHpkMe-Vgy6MLc5?usp=sharing). The raw data are `.mat` files with these measurements:

| State | Measured on |
| --- | --- |
| Mixed | H/V and D/A bases |
| D | H/V and D/A bases |
| L | H/V, D/A and L/R bases |

### How to run the analysis

Run the scripts from the `QRNG` folder, in this order:

| Step | Script | What it does |
| --- | --- | --- |
| 1 | `coincidences.py` | Computes the time between a photon in channel 2 and one in channel 3 or 4 |
| 2 | `cleandata.py` | Keeps the events that fall in the same time window, 3 ns by default |
| 3 | `trusted.py` | Trusted generator: estimates the min-entropy from the mixed and D states on the H/V basis |
| 4 | `SDI_uncertainty.py` | Finds a bound for the min-entropy with the uncertainty principle |
| 5 | `SDI_tomography.py` | Finds a bound for the min-entropy with a full tomography of the L state, and reconstructs its density matrix |
| 6 | `security.py` | Computes the security parameter of the leftover hashing lemma for different block lengths |

Run the first two steps once per file:

```bash
python coincidences.py --filename data/d_state_measured_on_da_basis.mat
python cleandata.py --path coincidences/d_state_measured_on_da_basis_coincidences.txt
```

The results are saved in the `results` folder, with their errors.

## Quantum key distribution (QKD)

With quantum key distribution, two distant users, called Alice and Bob, can share a secret key in a way that is provably secure. Alice prepares quantum states and sends them to Bob, who measures them.

The well-known BB84 protocol [5] was designed for single photons. Reliable single-photon sources are not available yet, so real systems use weak laser pulses instead. We analyze data from the **3-state 1-decoy protocol** [7], and compute the quantum bit error rate (QBER), the secret key rate and the key length.

### How to run the analysis

Run the scripts from the `QKD` folder, in this order:

| Step | Script | What it does |
| --- | --- | --- |
| 1 | `decoding.py` | Decodes the raw keys and saves them as CSV files |
| 2 | `basis_reconciliation.py` | Counts the errors and the observations for each basis and intensity, and the time needed to build the key |
| 3 | `security_bounds.py` | Computes the QBER and the secret key rate with their errors, as in [7] and [8] |

```bash
python decoding.py --filename QKD_Lab_data/input-keys.alice
```

`parameters.py` contains the parameters of the experimental setup.

<details>
<summary>Format of the raw key files</summary>

Each file is a sequence of blocks. A block starts with 8 bytes, a big-endian `uint64` with the length N of the block in bytes. The next N bytes contain the raw keys.

Two bits represent each state:

| Bits | `input-keys.alice` | `input-keys.bob` | `input-keys.decoy` |
| --- | --- | --- | --- |
| 00 | H | H | Strong intensity |
| 01 | V | V | Low intensity |
| 10 | D | D | Not used |
| 11 | A (not used in this protocol) | A | Not used |

The script expects this format, but you can adapt it to others.

</details>

## References

**QRNG**

1. M. Fiorentino, C. Santori, S. M. Spillane, R. G. Beausoleil and W. J. Munro. *Secure self-calibrating quantum random-bit generator*. Phys. Rev. A 75, 032334, 2007. [doi:10.1103/PhysRevA.75.032334](https://doi.org/10.1103/PhysRevA.75.032334)
2. M. Tomamichel and R. Renner. *Uncertainty relation for smooth entropies*. Phys. Rev. Lett. 106, 110506, 2011. [doi:10.1103/PhysRevLett.106.110506](https://doi.org/10.1103/PhysRevLett.106.110506)
3. G. Vallone, D. G. Marangon, M. Tomasin and P. Villoresi. *Quantum randomness certified by the uncertainty principle*. Phys. Rev. A 90, 052327, 2014. [doi:10.1103/PhysRevA.90.052327](https://doi.org/10.1103/PhysRevA.90.052327)
4. M. Tomamichel, C. Schaffner, A. Smith and R. Renner. *Leftover hashing against quantum side information*. IEEE Transactions on Information Theory 57(8), 5524-5535, 2011. [doi:10.1109/TIT.2011.2158473](https://doi.org/10.1109/TIT.2011.2158473)

**QKD**

5. C. H. Bennett and G. Brassard. Proceedings of the IEEE International Conference on Computers, Systems and Signal Processing, Bangalore, 175-179, 1984.
6. B. Huttner, N. Imoto, N. Gisin and T. Mor. *Quantum cryptography with coherent states*. Phys. Rev. A 51, 1863-1869, 1995. [doi:10.1103/PhysRevA.51.1863](https://doi.org/10.1103/PhysRevA.51.1863)
7. D. Rusca, A. Boaron, F. Grünenfelder, A. Martin and H. Zbinden. *Finite-key analysis for the 1-decoy state QKD protocol*. Applied Physics Letters 112(17), 171104, 2018. [doi:10.1063/1.5023340](https://doi.org/10.1063/1.5023340)
8. C. C. W. Lim, M. Curty, N. Walenta, F. Xu and H. Zbinden. *Concise security bounds for practical decoy-state quantum key distribution*. Phys. Rev. A 89, 022307, 2014. [doi:10.1103/PhysRevA.89.022307](https://doi.org/10.1103/PhysRevA.89.022307)
9. W. Hoeffding. *Probability inequalities for sums of bounded random variables*. Journal of the American Statistical Association 58(301), 13-30, 1963. [doi:10.1080/01621459.1963.10500830](https://doi.org/10.1080/01621459.1963.10500830)
10. C. Agnesi, M. Avesani, A. Stanco, P. Villoresi and G. Vallone. *All-fiber self-compensating polarization encoder for quantum key distribution*. Optics Letters 44(10), 2398, 2019. [doi:10.1364/OL.44.002398](https://doi.org/10.1364/OL.44.002398)

## License

Released under the [GNU General Public License](LICENSE).
