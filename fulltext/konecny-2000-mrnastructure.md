<!-- Konvertat von konecny-2000-jme-mrna-secondary-structures.txt. Suchhilfe, kein Beleg. Zitiert wird das Original. -->

[[Seite 1]] (Druckseite 238)

J Mol Evol (2000) 50:238–242
DOI: 10.1007/s002399910027


                                                                                                         © Springer-Verlag New York Inc. 2000




Concurrent Neutral Evolution of mRNA Secondary Structures and
Encoded Proteins

Jaromir Konecny,1 Michael Schöniger,1 Ivo Hofacker,2 Marc-Denis Weitze,1 G. Ludwig Hofacker1

1
    Theorectical Chemistry, Tech University Munich, Lichtenbergstr. 4, D 85747 Garching, Germany
2
    Theoretical Chemistry, University Vienna, Währingerstr. 17, A 1090 Vienna, Austria

Received: 4 June 1999 / Accepted: 12 October 1999




Abstract. Messenger RNA sequences often have to                          point mutations. Messenger RNAs of existing species, as
preserve functional secondary structure elements in ad-                  far as they are functionally selected, then have to com-
dition to coding for proteins. We present a statistical                  promise in their evolution between their own and the
analysis of retroviral mRNA which supports the hypoth-                   encoded protein’s function (King and Jukes 1969; White
esis that the natural genetic code is adapted to such                    et al. 1972; Min Jou et al. 1972; Ball 1973; Fitch 1974;
complementary coding. These sequences are still able to                  Hasegawa et al. 1979; Zama 1990; Huynen et al. 1992;
explore efficiently the space of possible proteins by point              Konings 1992). Twenty-seven years ago White et al.
mutations. This is borne out by the observation that, in                 (1972) argued that the redundancies in the triplet code
stem regions of retroviral mRNA foldings, silent muta-                   allowed for mRNA sequences satisfying structural re-
tions on one strand are preferentially accompanied by                    quirements for both protein and RNA. They concluded
conservative mutations on the other. Distances between                   that King and Jukes’ (1969) claim for selective neutrality
amino acids based on physicochemical properties are                      of mutations in redundant bases (synonymous mutations)
used to quantify the conservation of protein function                    had to be weakened. Ball (1973) enriched the discussion
under the constraint of maintained RNA secondary struc-                  by three alternative hypotheses concerning the relation-
ture. We find that preservation of RNA secondary struc-                  ship between secondary structures of mRNAs and the
ture by compensatory mutations is evolutionary compat-                   amino acid sequences encoded by them. His reasoning,
ible with the efficient search for new variants on the                   in the interpretation by Fitch (1974), was as follows.
protein level.
                                                                         (1) Secondary structure is a natural consequence of the
Key words: Neutral evolution — mRNA secondary                                physical chemistry and there is no optimization.
structures — Function conservation                                       (2) Optimization of secondary structure occurs only
                                                                             within the degeneracy of the genetic code.
                                                                         (3) Optimization of RNA secondary structure imposes
Introduction                                                                 limitations in the nucleotide sequence and therefore
                                                                             in the amino acid sequence as well.
The genetic code is known to create a high acceptance                    While Fitch felt that hypothesis 3 was biologically plau-
rate of amino acid replacements in proteins by random                    sible, he discarded it (in contrast to Ball) on account of
                                                                         his interpretation of MS2 viral coat protein data. Here we
                                                                         present evidence for hypothesis 3 by using an extended
Correspondence to: G. Ludwig Hofacker; e-mail: hofacker@theochem.tu-     computational analysis and relate this to other (prebiotic)
muenchen.de                                                              aspects of the genetic code’s determination.

[[Seite 2]] (Druckseite 239)

                                                                                                                            239




                                                                             Fig. 1. Secondary structure of the simian
                                                                             SIVAGM155 RRE sequence computed with
                                                                             RNAfold. Numbers indicate first, second, and
                                                                             third codon positions.


    The structure of the universal genetic code is such that   ture of this RNA is under selective pressure, most of the
it encodes 20 amino acids by 61 codons (43, of which 3         mutations in the stems have to be rejected or compen-
are stop codons). Note that the properties of an amino         sated by corresponding replacements of paired nucleo-
acid are essentially determined by the second position of      tides. Such double (or compensatory) mutations will
its codon, where U encodes large hydrophobic amino             most likely preserve the secondary structure of the func-
acids; C, uncharged, slightly hydrophilic ones; A, hydro-      tional RNA, while single, uncompensated, point muta-
philic, mainly charged ones; and G, mainly uncharged           tions can give rise to large conformational changes.
ones. Third positions are often degenerate, i.e., do not       Compensatory mutations are indeed frequently observed
determine the amino acid, and the mutation of such a           in phylogenetic data (Dixon and Hillis 1993).
position is called silent. The mutation of a first codon          It is therefore worth investigating whether a mutation
position causes mainly a change to a physicochemically         not affecting the function of the encoded protein would
related amino acid (a conservative mutation).                  also preserve the mRNA secondary structure with its
    The genetic code exhibits, beyond the well-known           biological function. It should be borne in mind that this
neutral replacement patterns of amino acid substitutions,      likely effect of complementary evolutionary compatibil-
optimal properties by favoring the simultaneous quasi-         ity differs greatly from the assumption that the redun-
neutral evolution of proteins encoded in two complemen-        dancy of the genetic code is used for optimal folding of
tary strands of DNA/RNA (Konecny et al. 1993, 1995).           mRNAs, especially for thermodynamic stability, as sug-
The principle of complementary coding of two proteins          gested by Fitch. The latter regarded pairing of second
on one double-strand must also hold if one protein is          and third codon positions (2–3 pairing) as optimal, i.e.,
coded by a folded, single-stranded RNA. Secondary, and         pairing of strong amino acid determining positions with
therefore tertiary, structure depends crucially on the         most degenerate ones. However, from the viewpoint of
stems of paired nucleotides. Thus, if the secondary struc-     evolutionary compatibility, pairing of fixed codon posi-

[[Seite 3]] (Druckseite 240)

240

tions with flexible ones (2–3 pairing) is highly disadvan-
tageous. Given the inflexibility of the second codon po-
sition, silent mutations in the third codon position of the
complementary strand cannot be compensated. In con-
trast to that, 1–3 pairing should be most favorable in
evolutionary terms because silent (acceptable) mutations
would be accompanied by conservative (often accept-
able) ones. If it is true that RNA secondary structures are
subjected to selection, then base pairing of this kind is
advantageous, allowing for the least restricted evolution
of complementary sites with respect to protein evolution.


Materials and Methods


The rev Responsive Element

To investigate further the interdependence of primary and secondary         Fig. 2. Algorithm to calculate the average antisense distance (ASD).
structures of mRNA, one needs to find examples of well-conserved            Each folded mRNA sequence (center) was subjected to all possible
foldings with a biological function. Such multiple coding systems were      silent mutations to determine ASD. The first codon GAU (Asp) allows
observed, for example, in some lentiviruses, including the rev respon-      for one silent mutation to GAC, which corresponds to the conservative
sive element (RRE; an RNA secondary structure involved in regulating        amino acid interchange from Ile (AUC) to Val (GUC) on the opposite
the transport of unspliced mRNA to the cytoplasm), which is located         strand (lower left). For the second codon GCA (Ala) three silent mu-
within the coding region of the env gene (Konings 1992). The essential      tations are possible (upper left), yielding amino acid replacements of
structure encompasses about 200 nucleotides and its structure is pre-       Leu (CUG) by Arg (CGG), Pro (CCG), and Gln (CAG) on the opposite
dicted to be a multibranched stem–loop (Fig. 1).                            strand. The Leu codon CUG can silently mutate to four others (upper
                                                                            right), whereas the Ile codon AUC allows for two silent mutations
                                                                            (lower right).
Secondary Structure Calculation
                                                                            Konings (1992) to be rather distinct and therefore represent a sample as
RNA secondary structures were computed using the RNAfold program
                                                                            independent as possible of the 60 RRE sequences that were available
from the Vienna RNA Package (Hofacker et al. 1994). The program
                                                                            then. We restrict ourselves to this limited number of sequences to keep
implements the calculation of minimum free energy structures and base
                                                                            our results comparable to those of the study by Konings (1992). In
pairing probabilities using the algorithms of Zuker and Stiegler (1981)
                                                                            order to judge how well the five native RRE sequences are adapted to
and McCaskill (1990). The energy parameters used in the current vision
                                                                            evolutionary compatible coding, we conducted Monte Carlo simula-
1.2 are identical to those in Zuker’s mfold 2.3 and are summarized by
                                                                            tions. Artificial sequences folding into the RRE secondary structure
Walter et al. (1994).
                                                                            were constructed by “inverse folding” using a version of the RNAin-
                                                                            verse program from the Vienna Package, modified to yield only se-
                                                                            quences without stop codons. The inverse folding procedure constructs
Computational Analysis and Simulation                                       sequences folding into a predefined target structure by an optimization
                                                                            procedure starting from a random sequence. In that way we generated
To assess the likely changes in functionality of a protein due to point     essentially unrelated sequences with the same secondary structure. The
mutations in its mRNA, we define “antisense distances” (ASD), de-           efficiency of this process depends strongly on the target structure. In
rived from neutral-evolution replacement frequencies (Dayhoff 1978).        particular, the existence of isolated base pairs, i.e., helices of length
Average ASDs for mRNAs were determined by the algorithm sketched            one, can make the search very slow. To obtain a sample of 200 se-
in Fig. 2: each possible silent mutation in stems of the RRE structure      quences for each native structure without excessive computational ef-
was compensated on the opposite strand under the assumption that base       fort, we not only used sequences that fold exactly into the target RRE
pairing is preserved. Usually, this compensatory mutation causes an         structure, but included sequences whose minimum free energy structure
amino acid replacement in the corresponding protein. The evolutionary       differs by a single base pair from the target structure.
distance between these two residues is quantified using a distance              For each randomized sequence the ASD was calculated by the
matrix based on the physicochemical properties of the amino acids           algorithm described above. The obtained distributions in Fig. 3 show
(Borstnik et al. 1987). If a silent mutation is compensated by a silent     that the native RRE sequences are well adapted to evolutionary com-
one on the opposite strand, we define the distance as zero. G–U pairs       patible coding, with statistical significance in three of five cases.
were not included in our analysis since they are much rarer than A–U
and G–C pairs and would by force introduce an artificial weighting, as
they contribute much less to the stability of the folded RNA structure.
After averaging over all mutation distances caused by all possible silent   Discussion and Conclusion
mutations on the opposite strand of the given mRNA structure, we have
a measure for the adaptation of the native sequence to evolutionary
compatible coding.
                                                                            In our view, Fig. 3 indicates that evolutionary compatible
    We used the data set of five human and simian RRE sequences that        coding plays a significant role in mRNAs with biologi-
were analyzed by Konings (1992). Those sequences were shown by              cally relevant, and therefore selected, secondary struc-

[[Seite 4]] (Druckseite 241)

                                                                                                                            241




                                                       Fig. 3. Average antisense distance distribution of 200 randomized
                                                       sequences of the same or very similar secondary structure. Arrows
                                                       indicate the value obtained for the natural sequence. The data set
                                                       comprises one representative sequence from each of four major
                                                       phylogenetic groups: human immunodeficiency virus groups 1 (A;
                                                       HIVPV22) and 2 (B; HIV2BEN), African green monkey virus (C;
                                                       SIVAGM155), and macaque virus (D; SIVMNE), as well as one
                                                       single species, the chimpanzee immunodeficiency virus (E: CIVCG).



tures. Vice versa, the mutational tolerance of those struc-        Our results enable us to gain better insights into the
tures reveals also the adaptation of the universal genetic      simultaneous evolution of folded mRNA molecules and
code to such multiple and complementary coding. In ad-          the proteins encoded by them. They shed new light on
dition, it underlines the importance of the complemen-          the emergence of the genetic code in a prebiotic RNA
tary relationships of the genetic code.                         world (Gilbert 1986). The first isolated RNAs had to
    RRE is known to be a unique example for a relatively        possess very compact and preserved structures to main-
large unit of mRNA that has a strongly conserved sec-           tain their function. It is a distinct possibility that the
ondary structure with an important biological function.         universal genetic code was optimized in this RNA world
Our calculations based on the assumption of complemen-          in accordance with the hypothesis of compatible coding
tary coding could not be performed with less obvious            (Konecny et al. 1993, 1995).
examples than RRE. To the best of our knowledge, there             Possible applications of this concept include the op-
is no other such striking instance available in the mRNA        timization of currently used RNA folding programs and,
databases. Nevertheless, with the upcoming wealth of            even more promising, the search for biologically impor-
new sequence data, we expect to find independent                tant mRNA structure elements in large sequence data-
mRNA sequences supporting our hypothesis.                       bases. We conjecture that those elements should adapt

[[Seite 5]] (Druckseite 242)

242

particularly well to evolutionary compatible coding in-                 King JL, Jukes TH (1969) Non-Darwinian evolution. Science 164:788
dicated by small average antisense distances.                           Konecny J, Eckert M, Schöniger M, Hofacker GL (1993) Neutral ad-
                                                                           aptation of the genetic code to double-strand coding. J Mol Evol
                                                                           36:407–416
                                                                        Konecny J, Schöniger M, Hofacker GL (1995) Complementary coding
References
                                                                           conforms to the primeval comma-less code. J Theor Biol 173:263–
                                                                           270
Ball LA (1973) Secondary structure and coding potential of the coat
                                                                        Konings DAM (1992) On the coexistence of multiple codes in mes-
    protein gene of bacteriophage MS2. Nature New Biol 242:44–45
                                                                           senger RNA molecules. Comp Chem 16:153–163
Borstnik B, Pumpernik D, Hofacker GL (1987) Point mutations as an
    optimal search process in biological evolution. J Theor Biol 125:   McCaskill JS (1990) The equilibrium partition function and base pair
    249–268                                                               binding probabilities for RNA secondary structure. Biopolymers
Dayhoff MO (1978) Atlas of protein sequence and structure, Vol 5.         29:1105–1119
    National Biomedical Research Foundation, Washington DC              Min Jou W, Haegeman G, Ysebaert M, Fiers W (1972) Nucleotide
Dixon MT, Hillis DM (1993) Ribosomal RNA secondary structure:              sequence of the gene coding for the bacteriophage MS2 coat pro-
    Compensatory mutations and implications for phylogenetic analy-        tein. Nature 237:82–88
    sis. Mol Biol Evol 10:256–267                                       Walter AE, Turner DH, Kim J, Lyttle MH, Muller P, Mathews DH,
Fitch WM (1974) The large extent of putative secondary nucleic acid       Zuker M (1994) Co-axial stacking of helices enhances binding of
    structure in random nucleotide sequences or amino acid derived        oligoribonucleotides and improves predictions of RNA folding.
    messenger-RNA. J Mol Evol 3:279–291                                   Proc Natl Acad Sci USA 91:9218–9222
Gilbert W (1986) The RNA world. Nature 319:618
                                                                        White HB III, Laux BE, Dennis D (1972) Messenger RNA structure:
Hasegawa M, Yasunaga T, Miyata T (1979) Secondary structure of
                                                                          Compatibility of hairpin loops with protein sequence. Science 175:
    MS2 phage RNA and bias in code word usage. Nucleic Acids Res
                                                                          1264–1266
    7:2073–2079
Hofacker IL, Fontana W, Stadler PF, Bonhoeffer S, Tacker M, Schuster    Zama M (1990) Codon usage pattern in a2(I) chain domain of chicken
    P (1994) Fast folding and comparison of RNA secondary structures.      type I collagen and its implications for the secondary structure of
    Monatsh Chem 125:167–188 (http://www.tbi.univie.ac.at/∼ivo/            the mRNA and the synthesis pauses of the collagen. Biochem Bio-
    RNA/)                                                                  phys Res Commun 167:772–776
Huynen MA, Konings DAM, Hogeweg P (1992) Equal G and C con-             Zuker M, Stiegler P (1981) Optimal computer folding of larger RNA
    tents in histone genes indicate selection pressures on mRNA sec-       sequences using thermodynamics and auxiliary information.
    ondary structure. J Mol Evol 34:280–291                                Nucleic Acids Res 9:133–148
