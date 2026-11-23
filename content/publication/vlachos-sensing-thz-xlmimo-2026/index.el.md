---
title: "Sensing-Aided ADMM for XL-MIMO Channel Estimation at the THz Frequency Band"
date: 2026-06-13
publishDate: 2026-06-13
authors: ['Vlachos, E.', 'Alexandropoulos, G. C.']
publication_types: ["1"]
abstract: "Τα συστήματα MIMO με εξαιρετικά μεγάλες στοιχειοκεραίες (XL-MIMO) στα Terahertz (THz) ταιριάζουν στο πρότυπο της ολοκληρωμένης αίσθησης και επικοινωνίας (ISAC), όμως το εξαιρετικά μεγάλο εύρος ζώνης τους προκαλεί διπλά ευρυζωνικές διαλείψεις (dual-wideband fading): ταυτόχρονη χωρική απόκλιση δέσμης (beam squint) και χρονική διασπορά πολλαπλών διαδρομών, που συζευγνύουν την εκτίμηση γωνίας και καθυστέρησης σε όλα τα ζεύγη κεραιών εκπομπής και λήψης. Η εργασία προτείνει έναν εκτιμητή καναλιού με υποβοήθηση αίσθησης, στον οποίο το μονοστατικό ραντάρ του σταθμού βάσης δίνει τις γωνίες αναχώρησης και τις καθυστερήσεις των διαδρομών. Με αυτές τις γωνίες, κάθε κεραία λήψης εκτιμά μόνο λίγα κέρδη διαδρομών αντί για ολόκληρη τη γραμμή του καναλιού της, οπότε αρκούν σύντομα πιλοτικά σήματα. Ένας αλγόριθμος ADMM (alternating direction method of multipliers) εκτιμά τα κέρδη αυτά με αραιότητα στο πεδίο των δεσμών (beamspace), ενώ ένα προσαρμοσμένο φίλτρο (matched filter) ανά διαδρομή ανακτά την υποστήριξη των καθυστερήσεων, που αποτελεί έξοδο αίσθησης χωρίς επιπλέον πιλοτικό φόρτο. Μια βελτίωση των γωνιών με βάση τα πιλοτικά περιορίζει σε λίγα dB το κόστος των σφαλμάτων γωνίας του ραντάρ. Οι προσομοιώσεις δείχνουν ότι η μέθοδος προσεγγίζει το όριο Cramér-Rao, ότι οι μέθοδοι αραιής ανάκτησης μένουν πολύ πίσω ακόμη κι όταν τα πιλοτικά κάνουν ολόκληρο το κανάλι αναγνωρίσιμο, και ότι το ραντάρ πρέπει να δίνει ακριβείς γωνίες, ενώ για τις καθυστερήσεις αρκεί μια χονδρική εκτίμηση."
featured: false
publication: "*2026 IEEE 1st Annual Integrated Sensing and Communication Conference (ISAC)*"
tags: ["Έρευνα", "ISAC", "THz", "XL-MIMO", "Εκτίμηση Καναλιού", "ADMM", "6G"]
research: ["channel-estimation"]
projects: ["eusome"]
url_pdf: "paper.pdf"
url_slides: "slides.pdf"
links:
  - name: Zenodo
    url: "https://doi.org/10.5281/zenodo.24404974"
---

## Key Contributions

- **Radar angles shrink the problem**: The base station's monostatic radar supplies the departure angles and the path delays. With these angles each receive antenna estimates only a few path gains instead of its full channel row, so short pilots suffice.
- **ADMM with a beamspace sparsity prior**: An ADMM algorithm estimates the path gains, while a per-path matched filter recovers the delay support. The delay support is a sensing output at no additional pilot overhead.
- **Robust to radar errors**: A pilot-based angle refinement keeps the cost of radar-grade angle errors to a few dB. The estimator approaches the Cramér-Rao bound, and sparse-recovery baselines remain far behind even when the pilots make the full channel identifiable.
