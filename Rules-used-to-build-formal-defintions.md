Draft of the "rules" used to build the formal definitions of the Crop Ontology traits.

## Morphological traits
#### Simple traits 

are defined as plant entity + attribute

        occurs_in Plant Entity (PO)
        affects_quality Quality (PATO)

#### Contents 

are defined as plant entity + compound + attribute (composition, content, concentration…)

        occurs_in Plant Entity (PO)
        affects_quality “Composition” (PATO)
        attribute_of compound (Chebi)

#### Categorical traits

case-by-case basis….
		
        occurs_in Plant Entity (PO)
        affects_quality hard to determine sometimes

Ex: branching habit, Growth form, pod beak (somehow related to the shape of the pod beak, if any), seed ends (somehow related to the shape of the seed),…

#### How to deal with ratio or proportion? 
        occurs_in Plant Entity (PO)
        affects_quality “proportionality to” (PATO)
        attribute_of Trait1 (CO or TO)
        relative_to Trait2 (CO or TO)

Note: when attribute is a biological process (transpiration), quality is taken from GO instead of PATO

#### Other

How to deal with Yield and Biomass?
How to deal with Qualifier (e.g. Leaf Dry Weight,…)?

## Biotic stress 

are defined as disease name (PDO = crop+pathogen+disease name)  + one or more plant part + attribute (severity, resistance…)

        occurs_in Plant Entity1 (PO) (OR occurs_in Plant Entity2 (PO), if several entities)
        affects_quality “resistance” (PATO)
        stressor disease (PDO)

## Abiotic stress 

are defined as plant part (whole plant?) + stress + tolerance or resistance (interchangeable terms)

        occurs_in Plant Entity (PO)
        affects_quality “resistance to” (PATO)
        stressor abiotic stress (EO)

## Phenological traits

Time related traits.

        occurs_in Plant Entity (PO)
        affects_quality “time” (PATO) (duration, onset, ...)
        attribute_of Process or a Trait (CO, TO or GO)

examples: 2 propositions 

* Flowering time: Flowering time == Time of emergence of first flower == TIME x Trait 

        occurs_in Whole Plant (PO)
        affects_quality “time” (PATO)
        attribute_of {
		        occurs_in Flower (PO)
                        affects_quality Onset (PATO)
		        }

* Flowering time: time of X development stage

        occurs_in Whole Plant (PO)
        affects_quality “time” (PATO)
        attribute_of “whole plant flowering stage ” (PO)

## Physiological traits
Similar to morphological traits
## Quality traits 
Similar to morphological traits
