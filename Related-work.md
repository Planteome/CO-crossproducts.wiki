###How traits can be modeled using BFO?
#### Trait definition
Trait: A distinguishing characteristic or quality of an organism. (Source: Acquaah, G. (2009). Principles of plant genetics and breeding. John Wiley & Sons.)

Phenotype: A biological characteristic or trait possessed by an organism that results from the expression of a specific gene. (Source: Acquaah, G. (2009). Principles of plant genetics and breeding. John Wiley & Sons.)

Trait: A measurable or observable characteristic of a cellular component, biological process, or molecular function that is part of, or has participant a plant anatomical entity and/or a plant structure development stage. (Source:TO)

Trait: exact synonym: Quality: A dependent entity that inheres in a bearer by virtue of how the bearer is related to other entities. (Source: PATO)

#### Trait in BFO

Trait is a Realizable Entity (dependent continuant)??

From Barry's slides (Truth of graphs, 2014): Measurement Datum is about a (Quality inheres in Independent Continuant) or (Process has participant Independent Continuant) and is concretized by a Quality (value)

proposition: Plant Trait is defined as a Quality and (inheres_in (Plant Anatomical Entity and part_of Plant Anatomical Entity or plant structure development stage)) or s_depends_on (Process and has_participant (Plant Anatomical Entity or plant structure development stage))

note: inheres_in: range: independent continuant that is not a spatial region (Source:BFO2 Reference)

### How traits (or related "concepts") are modeled in other ontologies?

#### OMP Ontology of Microbial Phenotypes

Phenotypes inheres in some (Process or Material Entity) 
Phenotypes has quality some Quality -> in that context, quality can be a Physical Object Quality or a Qualitative

#### MFOEM (Emotion Ontology built on Ontology of Mental Functioning and BFO)

Personality trait is a Realizable Entity

#### HP (Human Phenotype Ontology)

Defines abnormal phenotypes

Abnormal Phenotype has part (quality and inheres in part of some organism and has modifier some abnormal)

Note: some subclasses of Abnormal Phenotype (the ones related to processes) are defined as followed:
Abnormal Phenotype has part (quality and inheres in part of some Biological Process and has modifier some abnormal). I thus wonder if that means that a process can be a part of an organism, so an occurrent can be part of a continuant??? BFO2 Reference introduces the relations continuant_part_of and occurrent_part_of, where domains and ranges are continuant for the former and occurrent for the latter.

#### OBA (Ontology of Biological Attributes)

Plant trait  is a biological attribute and occurs in some whole plant and has quality some quality

Note: Plant Height is defined as biological attribute and has quality some height and attribute of some whole plant. Would it be classified as a Plant trait if it was not "forced" to be a Plant trait (subClassOf Plant trait). Test that.

#### DOID (Disease Ontology): not a trait but related to traits

No formal definition. Let's look at the "textual" definition ;-)

A disease is a disposition (i) to undergo pathological processes that (ii) exists in an organism because of one or more disorders in that organism.

A disease category: Bacterial infection disease is a disease by infectious agent that results_in infection, has_material_basis_in Bacteria. 

A specific Disease: Actinobacillosis is a commensal bacterial infectious disease that results_in infection, has_material_basis_in Actinobacillus ureae, which is a commensal of the human respiratory tract. The pathogen causes meningitis, endocarditis, bacteremia, atrophic rhinitis, bronchitis, pneumonia, conjunctivitis, peritonitis, and otitis media.