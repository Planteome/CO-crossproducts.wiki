Draft of the "rules" used to build the formal definitions of the Crop Ontology traits.
Currently under revision

## Plant Trait

       Quality and s_depends_on (Process or (Plant Entity or part_of Plant Entity))

## Morphological traits
#### Simple traits 

are defined as plant entity + attribute

        Quality (PATO) and inheres_in Plant Entity (PO) 

#### Contents 

are defined as plant entity + compound + attribute (composition, content, concentration…)

         “Composition” (PATO) and inheres_in (compound (Chebi) and part_of Plant Entity)

#### Categorical traits

case-by-case basis….
		
        Quality (hard to determine sometimes) and inheres_in Plant Entity (PO)
        

Ex: branching habit, Growth form, pod beak (somehow related to the shape of the pod beak, if any), seed ends (somehow related to the shape of the seed),…

#### How to deal with ratio or proportion? 
From OBA:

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

        "resistance” (PATO) and s_depends_on (Whole Plant and Disease (PDO))

## Abiotic stress 

are defined as plant part (whole plant?) + stress + tolerance or resistance (interchangeable terms)

        “resistance to” (PATO) and s_depends_on (Whole Plant (PO) and Stress (EO))

## Phenological traits???

Time related traits.

        “time” (PATO) (duration, onset, ...) 
        and s_depends_on ("Flowering" and has_participant Development Stage(PO))
        OR???
        “time” (PATO) (duration, onset, ...) 
        and s_depends_on (Development Stage and has_participant Whole Plant (PO))
        
Flowering is a process. Development Stage is time related so maybe it is an occurrent. But can it be considered as a process????
 
examples: 2 propositions 

* Flowering time: Flowering time == Time of emergence of first flower == TIME x Trait 
     
* Flowering time: time of X development stage


## Physiological traits
Similar to morphological traits
## Quality traits 
Similar to morphological traits
