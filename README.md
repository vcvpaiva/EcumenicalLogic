# Ecumenical Logic

Ecumenical systems let classical and intuitionistic logic coexist in one language. In Dag Prawitz's natural deduction system of 2015, the two logics share some connectives (conjunction, negation, the absurd and the universal quantifier) and keep their own versions of others (disjunction, implication, the existential quantifier). This repository collects the work on ecumenical logics I have done with Luiz Carlos Pereira and Elaine Pimentel, my drafts on the subject, and the papers that started it. It used to be a folder of the [DialecticaCategories](https://github.com/vcvpaiva/DialecticaCategories) repository.

## Papers

With Luiz Carlos Pereira and Elaine Pimentel.

1. [Translations and Prawitz's Ecumenical System](https://doi.org/10.1007/s11225-024-10105-5),
   L. C. Pereira, E. Pimentel and V. de Paiva. Studia Logica 113(2): 523–538, 2025. Open access. The ecumenical view is not the Gödel–Gentzen translation.

2. [An ecumenical notion of entailment](https://vcvpaiva.github.io/includes/pubs/2019-ecumenical.pdf),
   E. Pimentel, L. C. Pereira and V. de Paiva. Synthese 198 (Suppl 22): 5391–5413, 2021. A sequent calculus for Prawitz's system.

3. [Duas negações ecumênicas?](https://drive.google.com/file/d/1QRB3FogsTaYao3ef2luzXbBnfw9WmwZl/view?usp=sharing),
   L. C. Pereira, V. de Paiva and E. Pimentel. In G. D. Secco, F. T. Sautter, O. M. Esquisabel and W. Sanz (eds.), *De Mathematicae atque Philosophiae Elegantia: Notas Festivas para Abel Lassalle Casanave*, Cuadernos de Lógica, Epistemología y Lenguaje 18. College Publications, 2021. Two implications, but one negation.

4. [On Prawitz' ecumenical system](http://dx.doi.org/10.15496/publikation-35319),
   L. C. Pereira, E. Pimentel and V. de Paiva. In T. Piecha and P. Schroeder-Heister (eds.), *Proof-Theoretic Semantics: Assessment and Future Perspectives. Proceedings of the Third Tübingen Conference on Proof-Theoretic Semantics*, pages 27–30. University of Tübingen, 2019. An overview of Prawitz's system. The published slides omitted my name; see the [corrected version](http://ls.cs.uni-tuebingen.de/PTS3/proceedings/slides/Pereira_corrected.pdf).

5. [A proof theoretical view of ecumenical systems](https://vcvpaiva.github.io/includes/pubs/2018-pimentel.pdf),
   E. Pimentel, L. C. Pereira and V. de Paiva. Logical and Semantic Frameworks with Applications (LSFA 2018), short paper. Ecumenical systems seen from proof theory.

## Drafts

Comments very welcome.

* "Ecumenical Hyperdoctrines", Valeria de Paiva, 2026. Categorical semantics for propositional ecumenical logic: a Heyting hyperdoctrine whose fibres carry both a Heyting algebra and its ¬¬ Boolean reflection.
* "Ecumenical Negation: One or Two?", Valeria de Paiva, 2026. Why Prawitz's system has a single negation, although it has two implications. From discussions with Luiz Carlos Pereira and Dag Prawitz.

## Talks

* [Negation in the Ecumenical System](https://www.slideshare.net/slideshow/negation-in-the-ecumenical-system/250864424), Valeria de Paiva, Brasil–Colombia meeting, December 2021.
* [Classical and constructive logics together: Ecumenical systems](https://www.youtube.com/watch?v=M1yFhKKDrpI), Valeria de Paiva, Topos Institute, Berkeley Seminar (video), 202x.

## The initial inspirations

1. Dag Prawitz. Classical versus intuitionistic logic. In E. H. Haeusler, W. de Campos Sanz and B. Lopes (eds.), *Why is this a Proof? Festschrift for Luiz Carlos Pereira*, Tributes 27, pages 15–32. College Publications, 2015. [pdf](https://www.researchgate.net/profile/Bruno-Lopes-10/publication/279501355_Why_is_this_a_proof/links/62502728b0cee02d695b80f4/Why-is-this-a-proof.pdf#page=21)

2. Gilles Dowek. On the definition of the classical connectives and quantifiers. In the same volume, pages 230–240. [arXiv:1601.01782](https://arxiv.org/abs/1601.01782)

3. Peter Krauss. A constructive interpretation of classical mathematics. Technical report, University of Kassel, never published in a journal. Still need to find the text.

4. Luiz Carlos Pereira and Ricardo Oscar Rodriguez. Normalization, soundness and completeness for the propositional fragment of Prawitz' ecumenical system. Revista Portuguesa de Filosofia 73(3-3): 1153–1168, 2017. [JSTOR](https://www.jstor.org/stable/26291332)

## Ecumenical modal systems and later work by others

Luiz Carlos and Elaine, with co-authors, have extended the ecumenical systems to modal logics. They follow Simpson's characterisation of the alethic modalities: necessity is shared, while possibility comes in an intuitionistic and a classical version. The semantics is birelational, and restricted to the intuitionistic and shared connectives it is the usual birelational semantics of the intuitionistic modal logic IK of Fischer Servi, Plotkin–Stirling and Simpson.

* Sonia Marin, Luiz Carlos Pereira, Elaine Pimentel and Emerson Sales. [Ecumenical modal logic](https://arxiv.org/abs/2005.14325), 2020. Labelled systems.
* Sonia Marin, Luiz Carlos Pereira, Elaine Pimentel and Emerson Sales. [A Pure View of Ecumenical Modalities](https://doi.org/10.1007/978-3-030-88853-4_24). WoLLIC 2021, LNCS 13038, pages 388–407. Nested systems.
* Sonia Marin, Luiz Carlos Pereira, Elaine Pimentel and Emerson Sales. [Separability and harmony in ecumenical systems](https://doi.org/10.1093/logcom/exae058). Journal of Logic and Computation 35(6), 2025. [arXiv:2204.02076](https://arxiv.org/abs/2204.02076)
* Emerson Wendlingger Dantas Sales. [Modalities in Ecumenical Systems](https://repositorio.ufrn.br/bitstream/123456789/31223/1/Modalitiesecumenicalsystems_Sales_2020.pdf). Thesis, UFRN, advisor Elaine Pimentel, 2020.
* Elaine Pimentel and Luiz Carlos Pereira. [A Tour on Ecumenical Systems](https://doi.org/10.4230/LIPIcs.CALCO.2023.3). Invited talk, CALCO 2023, LIPIcs.

## Base-extension semantics

More recent work gives the ecumenical systems a proof-theoretic semantics, in the base-extension style of Sandqvist, with the classical connectives interpreted directly rather than through a translation.

* Victor Barroso-Nascimento, Luiz Carlos Pereira and Elaine Pimentel. [An ecumenical view of proof-theoretic semantics](https://doi.org/10.1007/s11229-025-05269-z). Synthese 206(4), article 197, 2025.
* Victor Barroso-Nascimento, Joaquim T. Waddington and Elaine Pimentel. [Connecting Base-Extension Semantics, Beth Semantics, and Ecumenical Logic](https://arxiv.org/abs/2610.38871). arXiv, 2026.
* Luiz Carlos Pereira, Victor Barroso-Nascimento and Elaine Pimentel. Glivenko's theorems from an ecumenical perspective. Abstract, SLALM.
* Victor Barroso-Nascimento. Logical ecumenism (Ecumenismo lógico). Thesis, PUC-Rio, 2018.
