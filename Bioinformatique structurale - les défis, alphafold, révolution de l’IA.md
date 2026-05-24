- structure 3D protéines
- Alphafold
- Révolution de l’IA en bioinformatique
- prompt can you please summarize and explain the principles of the technique explained in this paper in an understandable way?

- Livrables :
	- Présentation de 15 minutes
	- Rapport/tuto/instructions : file conducteur du cours avec explications et références. Capter l'attention des étudiants. Rendre le cours intéressant
	- Exercices : problèmes sur papier ou manipulation sur des sites internet
	
https://docs.google.com/presentation/d/18JIR0T6AC7BA6xkrJQSpcKlwdzln7SNlVQrA-vwR4J4/edit?slide=id.g99f2f57a71_0_217#slide=id.g99f2f57a71_0_217

## What is structural bioinformatics?

Structural bioinformatics is a branch of bioinformatics that combines biology, chemistry, and computational science, and focuses on the analysis and prediction of the three-dimensional structures of biological macromolecules, such as proteins, RNA, and DNA.

Structural bioinformatics, for example, plays a vital role in drug design by enabling the identification of potential drug targets and molecules that can interact specifically with these targets. Structural bioinformatics can also help identify structural abnormalities in proteins that can be linked to diseases, leading to better diagnostic and therapeutic strategies. 

In this course, we'll focus particularly of the prediction of proteins structures.

Source:
[Structural bioinformatics - Wikipedia](https://en.wikipedia.org/wiki/Structural_bioinformatics)
## Protein structure
Proteins are the end products of the decoding process that starts with the information in cellular DNA. As workhorses of the cell, proteins compose structural and motor elements in the cell, and they serve as the catalysts for virtually every biochemical reaction that occurs in living things.

The building blocks of proteins are amino acids, which are small organic molecules that consist of an alpha (central) carbon atom linked to an amino group, a carboxyl group, a hydrogen atom, and a variable component called a side chain.

![[Pasted image 20260513161547.png]]

Within a protein, multiple amino acids are linked together by **peptide bonds**, thereby forming a long chain. Peptide bonds are formed by a biochemical reaction that extracts a water molecule as it joins the amino group of one amino acid to the carboxyl group of a neighbouring amino acid. The linear sequence of amino acids within a protein is considered the **primary structure** of the protein.

The side chains of amino acids have different chemistries. The chemistry of amino acid side chains is critical to protein structure because these side chains can bond with one another to hold a length of protein in a certain shape or conformation. Because of side chain interactions, the sequence and location of amino acids in a particular protein guides where the bends and folds occur in that protein.

The primary structure of a protein — its amino acid sequence — drives the folding and intramolecular bonding of the linear amino acid chain, which ultimately determines the protein's unique three-dimensional shape.

Hydrogen bonding between amino groups and carboxyl groups in neighbouring regions of the protein chain sometimes causes certain patterns of folding to occur. Known as **alpha helices** and **beta sheets**, these stable folding patterns make up the **secondary structure** of a protein. 

The ensemble of formations and folds in a single linear chain of amino acids — sometimes called a **polypeptide** — constitutes the **tertiary structure** of a protein. Finally, the **quaternary structure** of a protein refers to those macromolecules with multiple polypeptide chains or subunits.

As proteins fold, they test a variety of conformations before reaching their final form, which is unique and compact. Folded proteins are stabilized by thousands of noncovalent bonds between amino acids. In addition, chemical forces between a protein and its immediate environment contribute to protein shape and stability. 

For example, the proteins that are dissolved in the cell cytoplasm have hydrophilic (water-loving) chemical groups on their surfaces, whereas their hydrophobic (water-averse) elements tend to be tucked inside. In contrast, the proteins that are inserted into the cell membranes display some hydrophobic chemical groups on their surface, specifically in those regions where the protein surface is exposed to membrane lipids. 

Since the cytoplasm is a crowded place, filled with many other macromolecules capable of interacting with a partially folded protein, inappropriate associations with nearby proteins can interfere with proper folding and cause large aggregates of proteins to form in cells. Cells therefore rely on so-called **chaperone proteins** to prevent these inappropriate associations with unintended folding partners. Chaperone proteins surround a protein during the folding process, sequestering the protein until folding is complete.

It is important to note, however, that fully folded proteins **are not frozen into shape**. Rather, the atoms within these proteins remain capable of making small movements.

Chaperones also assist in the refolding of proteins in cells. Folded proteins are actually fragile structures, which can easily denature, or unfold. Although many thousands of bonds hold proteins together, most of the bonds are noncovalent and fairly weak. Even under normal circumstances, a portion of all cellular proteins are unfolded. Increasing body temperature by only a few degrees can significantly increase the rate of unfolding. When this happens, repairing existing proteins using chaperones is much more efficient than synthesizing new ones. Interestingly, cells synthesize additional chaperone proteins in response to "heat shock."

All proteins bind to other molecules in order to complete their tasks, and the precise function of a protein depends on the way its exposed surfaces interact with those molecules, so there is a strong relationship between protein structure and protein function. The 3D shape of the protein determines the actions it can perform. Proteins with related shapes tend to interact with certain molecules in similar ways, and these proteins are therefore considered a **protein family**. The proteins within a particular family tend to perform similar functions within the cell.

Knowing the precise 3D shape of a protein allows scientists to understand how diseases occur and design highly targeted drugs or vaccines that fit into those specific molecular shapes.

Even though proteins are considered macromolecules, they are too small to visualize, even with a microscope. So, scientists must use indirect methods to figure out what they look like and how they are folded.

Source:
https://www.nature.com/scitable/topicpage/protein-structure-14122136/

## PDB

The **Protein Data Bank (PDB)** is the global, freely accessible digital archive that stores three-dimensional (3D) structural data for large biological molecules, such as proteins, DNA, and RNA.
It was founded in the 1970s, and since then it serves as a foundational resource for biology, medicine, and drug discovery by allowing researchers to view exactly how these essential molecules are shaped and how they function. 

Each entry in the PDB corresponds to a specific molecular structure. It provides exact 3D coordinates, mapping the spatial arrangement of every atom in a macromolecule. These structures are experimentally determined by scientists worldwide using techniques like X-ray crystallography, Nuclear Magnetic Resonance (NMR) spectroscopy, and Cryogenic Electron Microscopy (Cryo-EM). 

The archive is managed by the **wwPDB** (Worldwide Protein Data Bank), a collaborative international partnership between regional organizations in the US (RCSB), Europe (PDBe), Japan (PDBj), and the Biological Magnetic Resonance Data Bank.

Sources:
https://www.nsf.gov/impacts/protein-data-bank
https://pdb101.rcsb.org/learn/paper-models

## Some methods used to study protein structures
#### X-ray crystallography

**X-ray crystallography** is a classic technique used to determine the 3D atomic structure of proteins and other biomolecules. This method produced a huge fraction of the structures in the Protein Data Bank, before cryo-EM, about which we will talk about after, became dominant.

X-ray crystallography was first applied to solve and map 3D protein structures in the **late 1950s**. Before this, the technique could only define smaller, non-protein molecules like amino acids and penicillin.

The central idea is to shine X-rays through a crystal made of many identical protein molecule. The X-rays scatter in patterns that contain information about the protein’s 3D structure.

The first step is to purify the protein, so to get lots of the same protein, extremely pure, stable, and concentrated, because every molecule in the crystal must align consistently.

Then we need to grow a crystal, because a single protein scatters X-rays too weakly. Crystallization is one of the hardest parts, often the bottleneck of the method. The principle of crystallisation is to take a solution of the sample at high concentration and induce it to come out of solution: under the correct conditions crystals will grow. In this process, the protein molecules are coaxed into forming an ordered structure where they are all aligned similarly. A crystal contains trillions of identical copies, arranged periodically. That repetition amplifies the diffraction signal enormously.

Once we get the crystal, we can shine X-rays through the crystal. When X-rays hit electrons in the atoms, the waves scatter and interfere with each other, producing a diffraction pattern. The diffraction image is a kind of scrambled mathematical encoding of the molecule.

Crystallography then uses mathematics to reverse-engineer the molecule from that pattern.

After estimating the phases of the scattered waves, researchers use Fourier transforms to convert diffraction data into an electron density map. This is a blurry 3D cloud, showing where electrons probably are, and therefore where atoms likely sit. The mathematics behind is fundamentally Fourier analysis.

Researchers then trace the protein backbone, assign amino acids, place side chains, and refine positions computationally. At first the model may be rough, but iterative refinement improves it: the model is adjusted repeatedly until predicted diffraction patterns match experimentally observed patterns. The final result becomes a 3D atomic model of the protein.

Protein crystallography is difficult:
- Crystallization is hard, and many proteins refuse to crystallize (membrane proteins, flexible proteins, large complexes)
- X-rays damage crystals over time

Source:
https://pmc.ncbi.nlm.nih.gov/articles/PMC1186895/
#### Nuclear magnetic resonance (NMR) spectroscopy

Nuclear Magnetic Resonance (NMR) spectroscopy is a method that appeared already in the '50s, but was first applied to determine a 3D protein structure in **1984**.

The key idea is that some atomic nuclei behave like tiny magnets: if you place them in a strong magnetic field and hit them with radio waves, they absorb and re-emit energy in ways that depend on their chemical environment.

NMR works by using a very strong magnet to align atomic nuclei, which are then disturbed by radio waves, causing them to emit signals that reveal the molecule's chemical makeup

By measuring those signals, you can infer which atoms are present, how they are connected, how molecules are folded and even how molecules move.

NMR detects the exact environment of each atom within a molecule, revealing the structure, bonding, and behaviour of samples.

Unlike crystallography, NMR often studies molecules in environments closer to real biological conditions.

NMR transformed chemistry because it allowed researchers to determine molecular structures non-destructively, without crystallization, often in ordinary liquid solution.

NMR is especially powerful for small-to-medium proteins.

Source:
https://www.sciencedirect.com/topics/materials-science/nuclear-magnetic-resonance-spectroscopy
#### Cryogenic electron microscopy (cryo-EM)

**Cryo-electron microscopy (cryo-EM)** is the technique that has revolutionized structural biology over the last decade. Even though already between 1968 and 1990 the initial mathematical and computational techniques were developed to calculate 3D structural models from electron microscope images, only between 2012 and 2015 the "Resolution Revolution" occurred, bringing the technology to near-atomic resolution.

Cryo-EM is now one of the main ways scientists determine the 3D structures of: proteins, ribosomes, viruses, membrane complexes, and massive molecular machines.

It became famous because it helped solve structures that were extremely difficult for X-ray crystallography, and sometimes impossible for NMR.

Cryo-EM solved one of the biggest problems in structural biology: crystals are no longer needed.

The central idea of cryo-EM is, instead of crystallizing molecules, to rapidly freeze them in a thin layer of ice and directly image many individual particles with an electron microscope.
Then, computational algorithms combine thousands or millions of noisy 2D images into a high-resolution 3D structure. So cryo-EM is essentially the computational 3D reconstruction from electron scattering images.

First, researchers purify the molecule of interest, like a protein complex: a tiny droplet is placed on a microscopic grid. 

Next, it comes the “vitrification”: the rapid freezing. The sample is plunged into liquid ethane at extremely low temperatures. The water freezes so rapidly that it forms **vitreous ice**, that preserves molecules close to their natural state. This kind of ice, unlike the normal one, traps molecules in place without forming damaging crystals, that would scatter electrons badly and distort images. 

Then, the sample is analysed: instead of light, the microscope uses a beam of electrons. Electrons are used because their wavelengths are extremely small. That allows near-atomic resolution imaging. As electrons pass through the frozen sample they scatter off atoms and the detector records the resulting image. Researchers use very low electron doses, to avoid destroying the sample via radiation damage. Cryo-EM constantly balances information collection and sample destruction: this trade-off is central to the technique. 

The side effect of using very low electron doses is that resulting images are incredibly noisy and blurry : a single image often barely resembles a molecule. So, instead of relying on one image, cryo-EM uses hundreds of thousands or millions of particles of the same molecule, frozen in different orientations. Averaging them together dramatically improves signal-to-noise ratio.

The reconstruction step relies heavily on Fourier transforms and statistical averaging. Each 2D image is treated as a projection of the 3D object from a particular angle. By combining enough projections, algorithms infer the 3D structure and produces an electron density map.

Finally, researchers fit protein chains into the density map, assign amino acids and refine atomic positions to get the final molecular structure.

For decades, X-ray crystallography dominated structural biology. Cryo-EM initially had relatively poor resolution, but several breakthroughs (direct electron detectors lead to improvement in image quality, better image-processing algorithms lead to massive gains in reconstruction accuracy, increased computational power enabled large-scale averaging and classification) changed everything. Finally, Cryo-EM achieved near-atomic resolution for many complexes, becoming revolutionary.

However, despite the progress made in experimental techniques, determining protein structure experimentally is inherently time and labour-consuming, and involves many troubleshooting steps. As a result, the number of known protein sequences has always been greater than the number of available protein structures. In January 2024, the number of experimental structures available in the PDB was slightly over 215,000, in comparison to the staggering ~250 million protein sequences available through UniProt.

AlphaFold, as explained in following sections, revolutionised the field by providing an effective way to predict highly accurate protein structures.

Source:
https://pmc.ncbi.nlm.nih.gov/articles/PMC3537914/

## The protein folding problem

Short for "protein structure prediction problem". 
The challenge is: can we predict the final 3D structure from the amino acid sequence alone?

In 2008: paper https://pmc.ncbi.nlm.nih.gov/articles/PMC2680823/

*Structure genomics is probably one of the most noteworthy efforts in protein structure determination, which aims to obtain 3D models of all proteins by an optimized combination of experimental structure solution and computer-based structure prediction.*

*The crucial problems/efforts in the field of protein structure prediction include: first, for the sequences of similar structures in PDB (especially those of weakly/distant homologous relation to the target), how to identify the correct templates and how to refine the template structure closer to the native; second, for the sequences without appropriate templates, how to build models of correct topology from scratch.*

Before the deep-learning revolution predicting protein folding was a very hard problem.
There were two major approaches:
1. **Template-based modeling (TBM)**  
    If a similar protein structure already exists in the Protein Data Bank (PDB), you can use it as a scaffold/template.
2. **Free modeling / ab initio folding**  
    If no similar structure exists, you try to predict the fold from physics/statistics alone.

By 2008, template-based methods were becoming fairly effective for many proteins. But truly novel folds remained extremely difficult. 

Free modeling was considered one of the hardest problems in computational biology : researchers were trying to predict a protein’s 3D structure from sequence alone, without relying on a known similar structure.

The core difficulties came from several interconnected problems.

The first problem was that the conformational search space was astronomically large. A protein chain can rotate around many chemical bonds. Therefore, even a small protein has an enormous number of possible 3D conformations. Proteins fold quickly in nature, but a brute-force computational search through all possible conformations would take effectively forever. This prevents exhaustive exploration of all conformations. Researchers therefore had to use heuristics, like Monte Carlo sampling ([The Concise Guide to Monte Carlo Simulation](https://www.statology.org/the-concise-guide-to-monte-carlo-simulation/)) and simulated annealing ([Simulated Annealing Explained | Baeldung on Computer Science](https://www.baeldung.com/cs/simulated-annealing)), but these methods could still get trapped in bad local minima.
 
Another problem was that the physics models were imperfect. Free modeling relied heavily on approximating the physical forces governing proteins, like hydrogen bonds, van der Waals interactions, hydrophobic effects, entropy, etc. The problem is that accurately modeling all these interactions is extremely difficult, and even small inaccuracies could lead to a wrong structure.

One more problem was that long-range interactions were difficult to infer. Amino acids far apart in sequence may become neighbours in 3D space. Predicting these long-range contacts was extremely difficult.

An easier task was Template-based modeling. Finding similar structures was not too hard anymore: many proteins already had distant structural relatives in the PDB, so template detection became fairly mature and more feasible.

The new challenge became improving imperfect templates, modeling loops and side chains accurately. Structure refinement was the hardest open problem: researchers could often get “roughly correct” structures, but not highly accurate atomic models.

Small proteins (<100–150 residues), could sometimes be folded close to atomic accuracy, but scaling remained extremely hard. This severely limited the ability to assemble the correct global fold.

Many of these limitations were dramatically improved by DeepMind’s AlphaFold.   

Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC2680823/

## CASP

**CASP (Critical Assessment of Structure Prediction)** is a worldwide biennial community experiment that evaluates computational methods for predicting the three-dimensional (3D) structure of proteins from their amino acid sequences. It is the benchmark competition where researchers predict protein structures before experimental structures are released, so it is also the testing ground for validating Artificial Intelligence (AI) and computational tools in structural biology.

CASP is basically the “Olympics of protein structure prediction.” Researchers are given amino acid sequences for proteins whose structures have been experimentally solved but not yet publicly released. The challenge is to predict the 3D structure computationally, before the true answer is revealed. Then predictions are compared against reality.

CASP14 became historic because AlphaFold2 achieved accuracy close to experimental methods for many proteins. Before this protein structure prediction was considered one of biology’s hardest open problems. After CASP14, many scientists felt the field had fundamentally changed.

Sources:
https://pmc.ncbi.nlm.nih.gov/articles/PMC8726744/

## AlphaFold 

*Predicting the three-dimensional structure that a protein will adopt based solely on its amino acid sequence \[...\] has been an important open research problem for more than 50 years. Despite recent progress, existing methods fall far short of atomic accuracy, especially when no homologous structure is available. Here we provide the first computational method that can regularly predict protein structures with atomic accuracy even in cases in which no similar structure is known.*

AlphaFold was born as the evolution of many previous models built with Reinforcement Learning with the objective of learning how to play games (like chess, Go, StarCraft, etc.) and win adversaries. AlphaFold is the algorithm DeepMind wanted to create to address and solve the protein folding problem.

AlphaFold does **not** simulate folding atom-by-atom like molecular physics software.

Instead, it learns patterns from known protein structures, evolutionary history, huge protein databases and statistical regularities.

The central idea is that evolution contains structural information. If two amino acids mutate together across evolution, they are often physically close in 3D space. This is called **co-evolution**. AlphaFold learns these patterns automatically.

The system uses two inputs:
1. The raw amino acid sequence
2. Multiple Sequence Alignment (MSA): basically evolutionary memory extracted from millions of years of biology. Researchers gather many related proteins from evolution. By comparing thousands of related sequences, AlphaFold can detect conserved regions, correlated mutations, and evolutionary constraints. 

The network is end-to-end: from the sequence and MSA, AlphaFold directly predicts the 3D coordinates of atoms.

The architecture of AlphaFold introduces several innovations.

AlphaFold creates and stores learned internal representations (embeddings) of sequence information and pairwise residue relationships. 
Sequence information means information about each residue (like its biochemical properties) across many aligned evolutionary sequences. We can summarize it as: what we know about this amino acid and its evolution.
AlphaFold also keeps information for every pair of residues, a representation that tries to capture their distance, orientations, possible contact, and geometric constraints. Here, the information tries to answer the question: how are these two amino acids related in 3D space? These representations are repeatedly updated.

(What is a residue? A **residue** is the part of amino acid that remains after it has been incorporates into a polypeptide chain through a peptide bond. When two amino acids join, a condensation reaction occurs, releasing a water molecule. The remaining structure of the amino acid, minus the hydrogen and oxygen atoms lost during this reaction, is calles a residue. Each residue retains its side chain, which carries the chemical properties unique to that amino acid).

One of the most important innovations is the central block: the Evoformer. This is a deep neural network block that processes evolutionary information, exchanges information between residues using attention mechanisms similar to those in Tranformers, and updates pairwise interactions. Simplified, information about individual amino acids in the sequence and information about relationships between pairs of amino acids are repeatedly exchanged in an iterative process that allows the network to progressively infer:
- which residues interact,
- the approximate geometry,
- the global fold organization.

The Evoformer repeatedly updates the MSA representation and the pair representation, using attention mechanisms. Attention helps the model learn long-range interactions and global dependencies. This is critical because proteins contain interactions between distant residues. Without attention, capturing those global relationships would be much harder. 

In AlphaFold2 there are 48 Evoformer blocks. Each Evoformer block itself contains multiple sublayers, so the effective depth is extremely large. These Evoformer blocks are followed by the structure module. After many iterations of reasoning about residue relationships, AlphaFold converts this information into actual 3D coordinates. This module predicts positions, orientations, and atomic geometry, so actual atomic coordinates, that must obey physical consistency. 

The structure module uses geometric transformations and rigid-body reasoning. The key idea is that the network must understand 3D geometry in a rotation-consistent way. If you rotate the protein, the prediction should rotate correctly too. That property is called rotational equivariance or invariance.

One elegant trick in AlphaFold2 is called **recycling**. AlphaFold runs the prediction multiple times. The output structure is fed back into the network, to keep refine it. This iterative refinement greatly improves accuracy.

A simplified view of the full pipeline is:

Protein sequence
        +
Evolutionary sequences (MSA)
        ↓
Initial embeddings
        ↓
48 Evoformer blocks
(sequence ↔ pair reasoning)
        ↓
Structure module
        ↓
3D coordinates
        ↓
Recycling/refinement
        ↓
Final structure

AlphaFold was trained on experimentally solved structures from the PDB, using evolutionary databases for MSA, and millions of sequences.

The exact parameter count for the model is not stated in the main paper, but estimates from analyses and open implementations place AlphaFold2 around **90–100 million parameters** for the main model.

The network learns geometric constraints, residue interactions, and statistical folding patterns without memorizing structures directly, but learning structural regularities.

Before AlphaFold many systems predicted contacts between amino-acids first, then separately built structures, then separately refined them. AlphaFold unified all of this into one end-to-end architecture. That let the network jointly learn evolution, geometry, folding constraints and structure generation. 

AlphaFold was revolutionary. The breakthrough was not one single trick, but the combination of deep learning, evolutionary information, attention mechanisms, geometric reasoning, iterative refinement, and end-to-end training. Together, these produced a dramatic jump in accuracy at the CASP14 competition. The main paper about the launch of AlphaFold reports near-experimental accuracy for many targets.

In summary:
1. Proteins with similar evolutionary histories contain structural clues.
2. AlphaFold learns residue-residue geometric relationships.
3. The Evoformer repeatedly refines sequence and pair representations.
4. Attention mechanisms capture long-range interactions.
5. The model directly predicts 3D coordinates end-to-end.
6. Recycling iteratively improves the structure.

Sources:
https://pmc.ncbi.nlm.nih.gov/articles/PMC8371605/
https://pmc.ncbi.nlm.nih.gov/articles/PMC8592092/

## What AlphaFold does NOT fully solve

AlphaFold solved a major _part_ of protein structure prediction. It accelerated biological research. It helped researchers study proteins that are hard to analyze experimentally. It opened new possibilities in medicine, drug discovery, and biotechnology. But it did **not** fully solve the broader biological problem of understanding proteins.

Given an amino acid sequence and evolutionary information, AlphaFold can predict a likely 3D structure for a single protein, often with accuracy close to experiments. But the problem is much more complex. Proteins depend on cellular environments, and often function through dynamics rather than through one rigid structure. Therefore, there are some major remaining challenges that we try to discuss as follows.

### 1. Predicting structures from a single protein sequence

One of AlphaFold’s biggest strengths is also one of its dependencies:  it relies heavily on **evolutionary information**. Indeed, AlphaFold does not look at a protein sequence completely “in isolation” : with multiple sequence alignment as input, it compares the sequence to many related protein sequences from evolution. 

The idea is that if two amino acids tend to mutate together across evolution, then they are probably physically close in the folded protein structure. This evolutionary signal gives AlphaFold enormous predictive power.

The limitation is that some proteins do not have many known evolutionary relatives.

For example, newly discovered proteins, synthetic proteins, highly unusual proteins, viral proteins,  or proteins from poorly studied organisms don't have much evolution information available.

In these cases, the model becomes less reliable because it has fewer evolutionary patterns,
fewer examples of similar structures, and less statistical guidance.

This is one reason why researchers still want methods capable of predicting structures from a **single sequence alone**.

### 2. Interpolation vs understanding

Some scientists argue AlphaFold is extremely good at recognizing patterns from known proteins, but less capable of truly understanding folding physics. AlphaFold is excellent at predicting structures similar to what it has effectively “seen before,” but it may struggle with genuinely novel situations.

This is why predictions become riskier for proteins very different from the training data.

### 3. Proteins are dynamic, not static

This is probably the _most important_ limitation emphasized in the newer papers. AlphaFold usually predicts **one structure** for one protein.

But real proteins are not frozen objects. They constantly move, interact, change shape, and transition between many conformations.

This collection of possible shapes is called a **conformational ensemble**.

Many proteins function _because_ they change shape. For example, enzymes open and close during catalysis, signalling proteins activate only in certain conformations, and receptors change conformation when binding molecules. Proteins more often transitions between structures, rather than keeping the same static one.

AlphaFold generally predicts the most probable or stable structure. But important biological events may happen in rare conformations, transient intermediate states, or short-lived structures.
Those may be exactly the states important to analyse for disease, drug binding, or signalling.

A major example involves **drug discovery**: some drug-binding pockets appear only temporarily during protein motion. These are sometimes called **cryptic pockets**. If AlphaFold predicts only the average or most stable structure the pocket may never appear, and researchers may miss important drug targets.

Another limitation is that AlphaFold often predicts almost the same structure for a normal protein, and a mutated disease-causing version of it. Disease may come from altered flexibility, or altered probabilities of certain conformations, and not necessarily from a large visible structural change. The issue is that static prediction misses much of this.

To make it more complex, some proteins do not have one stable structure at all. These are called **intrinsically disordered proteins (IDPs)**, or proteins with intrinsically disordered regions (IDRs).
Instead of folding into one stable shape, they exist as constantly changing ensembles of conformations.

AlphaFold was trained largely on the Protein Data Bank (PDB): a database dominated by proteins with stable experimentally resolved structures.

As a result, when AlphaFold tries predicting the structure of IDPs, it may produce low-confidence predictions, fragmented structures, or artificially ordered regions. This is not a niche problem. Disordered proteins are heavily involved in cell signalling, regulation, gene expression, neurodegenerative diseases, cancer, etc.

So some of the biologically most important proteins are precisely the ones hardest to model with static prediction methods.

### 4. Predicting protein complexes and interactions

Many proteins do not work alone. They interact with other proteins, DNA, RNA, membranes, etc.
Understanding these interactions is often more important than knowing the isolated protein structure. 

Many proteins behave differently depending on pH, salt concentration, membrane environment, etc. AlphaFold predictions omit this context, but it may fundamentally alter the protein structure or function.

Moreover, predicting how two proteins dock, how their flexible interfaces behave, or how transient interactions (extremely weak and temporary) form between them is vastly harder. AlphaFold-Multimer improved this area, but performance is still less reliable than for single proteins.

### 5. AI predictions still require experiments

A common misunderstanding is that “AlphaFold replaced experimental biology.” But this idea is wrong.

Experimental methods (X-ray crystallography, cryo-electron microscopy, NMR spectroscopy, etc.) remain essential, because experiments provide validation, dynamics, and biological context.

An AlphaFold prediction is a highly informed model, but not a direct physical observation.
Researchers therefore still validate predictions experimentally, especially in drug design, disease research, and biotechnology.

### 6. Structure does not automatically explain function

Another crucial point is that knowing a structure does **not** automatically explain what a protein does.

Two proteins may have similar structures, but different biological roles or huge functional differences.

Protein function often depends on dynamics and environment. So the bigger challenge is becoming to understand how proteins behave inside living systems, not simply the shape they have.

### The next major challenge

The new challenge is predicting full ensembles of protein conformations. This is much harder than predicting one structure. One major reason is that there is no equivalent of the Protein Data Bank for protein dynamics.

Researchers lack massive standardized datasets of protein motions, consistent ensemble representations, and high-resolution dynamic measurements.

This makes training AI systems for dynamics much more difficult.

Sources:
https://onlinelibrary.wiley.com/doi/full/10.1002/qub2.70035
https://pmc.ncbi.nlm.nih.gov/articles/PMC11892350/
https://pmc.ncbi.nlm.nih.gov/articles/PMC10011655/

## AI Revolution
https://pmc.ncbi.nlm.nih.gov/articles/PMC11413381/
Take inspiration from: 
Artificial intelligence (AI) in bioinformatics ==refers to the use of machine learning, deep learning, and generative AI to analyze and interpret massive biological datasets==. It transforms computational biology from rule-based analysis into predictive modeling, dramatically accelerating genomic research, protein structure prediction, and drug discovery. [](https://pmc.ncbi.nlm.nih.gov/articles/PMC11413381/)

AI is deeply integrated into biological research, handling tasks that require processing massive, multidimensional datasets. Key applications include: 

Core Areas of Application

- **Protein Folding:** AI foundation models—such as AlphaFold—can accurately predict a protein's 3D structure from its amino acid sequence in minutes, a process that used to take years of experimental work.
- **Genomic Sequencing:** Tools like Google's DeepVariant utilize deep neural networks to process next-generation sequencing (NGS) data, identifying genetic variants and anomalies with unprecedented accuracy.
- **Drug Discovery:** Generative models are used to design and synthesize completely new molecules, predict their binding affinity to target proteins, and optimize drug candidates for clinical trials.
- **Multi-Omics Analysis:** AI algorithms can integrate complex data (genomics, transcriptomics, proteomics) to unravel disease pathways and map gene regulatory networks. [](https://pmc.ncbi.nlm.nih.gov/articles/PMC12596291/)

Why AI is Transforming the Field

- **Pattern Recognition:** AI excels at finding non-linear, complex relationships in biological systems that traditional statistical models might miss.
- **Efficiency:** It drastically reduces the time and resources required for high-throughput screening in drug development.
- **Predictive Power:** AI models have evolved from simply organizing biological databases to making actionable, real-world predictions about disease progression and personalized medicine. [](https://ranchobiosciences.com/blog/artificial-intelligence-and-bioinformatics)

Local Research and Resources

If you are located in or near Lausanne, you have access to a world-class hub of bioinformatics and AI innovation:

- **SIB Swiss Institute of Bioinformatics:** The SIB is actively researching how to apply generative AI to the life sciences safely and efficiently. You can explore their research and resources on [SIB Trustworthy AI](https://www.sib.swiss/trustworthy-ai).
- **EPFL:** The École Polytechnique Fédérale de Lausanne hosts various laboratories dedicated to machine learning in computational biology, bridging computer science and the life sciences. [](https://www.sib.swiss/fr/ia-fiable)

While AI will not replace human bioinformaticians, it will fundamentally transform their roles, requiring professionals to learn and adapt to AI-driven pipelines.