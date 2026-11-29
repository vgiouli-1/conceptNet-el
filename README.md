# ConceptNet-el
ConceptNet-el version 2.2 (last update: 2026-11-29) is a computational lexicon of Modern Greek that is conceptually organised as a linguistic ontology. It currently comprises c. 38K tokens (i.e., unique instances of meaning and form combination). In the latest version of the lexicon, prepositions and conjunctions have also been included. Both single- and multi-word entries are included in the lexicon. These are specified for (a) features on lexical-semantic relations (i.e, synonymy, antonymy); (b) lexical relations such as word families, allomorphs, syntactic variants, etc.; (c) morphosyntactic properties (PoS, gender, declension, argument structure, word-specific information, etc.), and (d) morphosemantic relations. Properties of lexical entries have been encoded as attribute-value pairs. 

## Guidelines to open the ontology
1. Download or clone the repository and keep the three Protégé files together in the same directory. The project refers to the schema and instance files by their exact filenames.
2. Launch Protégé 3.5 and open ConceptNet-EL-v2.2.pprj. The supplied files were saved in Protégé 3.5 (Build 663) and use the Protégé-Frames CLIPS format.
3. Use Classes to browse the hierarchy, Slots to inspect relation definitions, and Instances to view lexical entries and concepts.



### ConceptNet-EL entries by part of speech

| Part of speech | Single-word entries | MWEs   | Total |
|:---------------|--------------------:|-----------------------------:|------:|
| Adjective      |               6,807 |   65   |  6,872 |
| Adverb         |               2,401 |  473   |  2,874 |
| Conjunction    |                  14 |    6   |     20 |
| Noun           |              18,613 |1,987   | 20,600 |
| Preposition    |                  48 |    2   |     50 |
| Verb           |               6,060 |1,572   |  7,632 |
| **Total**      |          **33,943** |**4,105**| **38,048** |




### ConceptNet-EL changelog
2023-12-31
Added
- Introduced lemma-level representation in the SIGNIFIER branch through the LEXICAL_ENTRY class. The has_sense property links each lemma to one or more SIGNIFIER instances, and has_lemma provides the inverse link.
- Added is_morphoDerived_from(derivative, base) to encode morphological derivation between lemmas. For example, is_morphoDerived_from(καθαρίζω, καθαρός) links the verb καθαρίζω (‘to clean’) to its adjectival base καθαρός (‘clean’), with the pattern V:Adj.
- Added eight derivation patterns, ordered by the part of speech of the derivative and then the base: Adj:Adv, Adj:N, Adj:V, N:Adj, N:N, N:V, V:Adj, and V:N. Added schema features for nominalization, reborrowing, and loanwords.
- Introduced the AFFIX class with 285 prefix and suffix entries, predominantly suffixes.
- Defined directed, part-of-speech-specific morphosemantic relations between lexemes mapped to concepts in the SIGNIFIED branch. Where applicable, inverse relations were defined, as in hasAgent(σώζω, σωτήρας) and AgentOf(σωτήρας, σώζω).
Planned
- Add has_root, has_prefix, and has_affix to record stems, prefixes, and affixes.

### Acknowledgements
The work has received funding from two national projects, namely POLYTROPON (KRIPIS-GSRT, MIS: 448306), DRASIS, and "AIO IEL –Strategic Planning and Infrastructures of ILSP" projects; it has also received internal funds from ILSP.  The lexicon is being extended and enriched.

### Cite as 
If you use the resource, please cite it as:

Φωτοπούλου, Α., και Γιούλη, Β. (2017). Από την Έκφραση στο Πολύτροπο: σχεδιασμός και οργάνωση ενός εννοιολογικού λεξικού. Proceedings of the ICGL12, 1, pp. 327-339, Berlin, Edition Romiosini/CeMoG

Fotopoulou, A., Markantonatou, S., & Giouli, V. (2014). Encoding MWEs in a conceptual lexicon. In Proceedings of the 10th Workshop on Multiword Expressions (MWE) (pp. 43-47).

Giouli, V., & Sidiropoulos, N. F. (2021). Making dictionaries visible, accessible, and reusable: the case of the Greek Conceptual Dictionary API. EURALEX XIX.

