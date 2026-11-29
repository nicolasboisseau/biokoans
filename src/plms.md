# Open sourced Protein Language Models

This page is a compact review of the main protein language models issued in open source.
Folding models are not covered in this page.


## pLMs based on sequence

|model|year|architecture|type|comment|
|--|--|--|--|--|
|ProtBERT|2020|BERT|proteins|global attention layers|
|ESM-1|2020|BERT|proteins|protein_bert_base|
|ESM-1b|2020|ROBERTA|proteins|roberta_large|
|ESM-1v|2021|ROBERTA|proteins|roberta_large - trained on uniref90|
|ProtT5|2021|T5 encoder-decoder (XL = T5-3B, XXL = T5-11B), encoder used for embeddings|proteins|ProtTrans; pretrained on BFD100 then refined on UniRef50 (45M seqs), seq len 512, span-corruption objective (15% of residues masked); open weights on HF: Rostlab/prot_t5_xl_uniref50, Rostlab/prot_t5_xxl_uniref50|
|AntiBERTy|2021|BERT, 8 layers x 512 hidden (8 heads), 26M params, MLM + classification heads (species, chain type, CDR grafting)|antibodies|558M antibody variable-domain seqs from OAS; MIT code + weights (HF jeffruffolo/AntiBERTy, arXiv 2112.07782); embeddings used by IgFold|
|ESM2|2022|encoder-only transformer, BERT-style MLM + RoPE positional embeddings|proteins|6 scales 8M-15B on UniRef50 (650M = 33 layers x 1280 dim, 15B = 48 x 5120); 3B is the ESMFold backbone|
|AbLang-1|2022|RoBERTa-style encoder (AbHead, hidden 768), MLM|antibodies|heavy model on 14.1M OAS heavy seqs, light on 187K light seqs; MLM: 1-25% of residues selected, 80/10/10; restores missing residues (*) better than IMGT germlines and ESM-1b, 7x faster|
|ProteinBERT|2022|BERT-inspired with separate local (per-residue conv) and global (whole-sequence) representations, linked by global-attention layers of linear (not quadratic) complexity in seq length; ~16M params; flexible input lengths 128/512/1024 tokens|proteins|pretrained on ~106M UniRef90 proteins with a mixed MLM + ELECTRA objective plus a GO-annotation-recovery auxiliary task; open-source MIT: GitHub nadavbra/protein_bert (Keras/TF), HF GrimSqueaker/proteinBERT and Zakia/ProteinBERT, unofficial PyTorch port lucidrains/protein-bert-pytorch; Bioinformatics 38(8):2102-2110, doi 10.1093/bioinformatics/btac020 (bioRxiv 2021.05.24.445464); SOTA on TAPE benchmarks at the time, small and fast; NOT the same model as ProtTrans ProtBERT (different team, architecture, objective, data)|
|ESM-C|2024|encoder-only transformer, Pre-LN + RoPE + SwiGLU, no biases|proteins|300M/600M/6B, MIT weights; 6.2T tokens from UniRef+MGnify+JGI (70% identity clusters), context 512 then 2048; 300M ~ ESM2-650M perf; representation model, generation is ESM3|
|AbLang-2|2024|encoder-only transformer, 12 layers x 480 hidden (20 heads), SwiGLU + RoPE|antibodies|OAS 35.6M unpaired + 1.26M paired; unpaired and paired checkpoints (ablang2-paired); reduces germline bias for residue prediction and design|
|IgBert|2024|BERT-large = ProtBert (30 layers x 1024 hidden, FFN 4096, 16 heads, ~420M params), MLM 15% (80/10/10), initialised from ProtBert-BFD weights|antibodies|stage-2 pre-training on >2B unpaired OAS seqs (HF Exscientia/IgBert_unpaired), then fine-tuned on ~2M paired OAS heavy+light seqs (95% MMseqs2 clusters, HF Exscientia/IgBert), MIT, arXiv 2403.17889; SOTA vs other pLMs on sequence recovery (CDR masking), binding affinity and expression prediction; handles unpaired or paired input|
|nanoBERT|2024|BERT/RoBERTa encoder, MLM; nanoBERT_small = 6 layers x 320 hidden (20 heads, FFN 3072, ~14M params, max 202 positions), nanoBERT_big = AntiBERTa-like 86M params (hidden 768)|nanobodies (VHH)|MLM on 10M non-redundant INDI nanobody seqs (100k val) following AntiBERTa/AntiBERTy protocols; gene-agnostic position-wise infilling / mutational map of VHH sequences; HF NaturalAntibody/nanoBERT (small ckpt, CC-BY-NC-SA-4.0), Bioinformatics Advances 2024 doi 10.1093/bioadv/vbae033 (bioRxiv 2024.01.31.578143); outperforms human-antibody pLMs and ESM-2 on natural nanobody infilling|

To add: IgT5, IgLM

## Multimodal pLMs


### Trimodal models

|model|year|architecture|type|comment|
|--|--|--|--|--|
|ESM3|2024|multimodal generative transformer (sequence+structure+function token tracks)|proteins|1.4B open (`esm3_sm_open_v1`), also 7B and 98B; generative masked LM with iterative sampling over all tracks; 98B trained on 2.78B proteins / 771B tokens; generated esmGFP|

### Sequence and structure based models
|model|year|architecture|type|comment|
|--|--|--|--|--|
|SaProt|2023|SaProt|proteins|structure-aware vocabulary combining residues with Foldseek 3Di states|
|ProstT5|2024|T5 encoder-decoder, ProtT5-XL-U50 scale (24 layers x 1024 dim, d_ff 16384, ~3B params); span-corruption continued on 3Di+AA then bilingual translation; finetuned from ProtT5-XL-U50|proteins (seq + 3Di structure)|translates between AA sequences and 3Di structure strings (Foldseek 20-state alphabet) on 17M high-quality AlphaFoldDB structures; direction via \<AA2fold> / \<fold2AA> prefix tokens, 3Di cast to lowercase; uses: embeddings, AA->3Di "folding" feeding Foldseek (3 orders of magnitude faster 3Di derivation), 3Di->AA inverse folding, remote homology (SCOPe40), CATH classification; HF Rostlab/ProstT5 (MIT), NAR Genom Bioinform 6(4):lqae150 (bioRxiv 2023.07)|
|ProSST|2024|Transformer encoder, 12 layers x 768 hidden (12 heads, FFN 3072, ~86M params, relative positions) with sequence-structure disentangled attention (aa2pos/pos2aa/aa2ss/ss2aa) + GVP structure quantizer, MLM 15%|proteins (seq + quantized structure)|structure -> tokens via GVP encoder of each residue's local environment + pre-trained k-means clustering into K discrete tokens (K=20/128/512/1024/2048/4096, one HF ckpt per K); pretrained with MLM on 18.8M AlphaFoldDB structures (90% set, 100k val, >30% identity dedup, max 2048 residues); HF AI4Protein/ProSST-2048 etc., GitHub openmedlab/ProSST (also in VenusFactory2); NeurIPS 2024, bioRxiv 2024.04.15.589672; SOTA zero-shot mutation-effect prediction (ProteinGym) among baselines incl. SaProt/ESM-2|
|SaNano|2026|SaProt|VHH|fine-tuned from SaProt-650M on VHH sequences, using sequence plus predicted structure.|


### Inverse Folding models (Sequence and structure)

|model|year|architecture|comment|
|--|--|--|--|
|ESM-IF|2022|GVP-Transformer (ckpt esm_if1_gvp4_t16_142M_UR50): 4 GVP invariant geometric layers on the backbone graph + 16-layer transformer decoder, 142M params, autoregressive sequence decoding; structure input = backbone atom coordinates (N, Ca, C) as node/edge features (distances, frames, dihedrals), not tokens|trained on CATH 40% non-redundant experimental structures + 12M AlphaFold2-predicted structures of UniRef50 sequences; 51% native sequence recovery on structurally held-out CATH backbones (72% for buried residues), +8.9pp over CATH-only training; also zero-shot mutation-effect scoring, complexes, interfaces, partial masking; open weights (MIT) in facebookresearch/esm examples/inverse_folding; Hsu et al., ICML 2022, PMLR 162:8946-8970 (bioRxiv 2022.04.10.487779)|
|ProteinMPNN|2022|MPNN: 3 encoder + 3 decoder layers, 128 hidden dims; order-agnostic autoregressive decoding (random permutation order instead of fixed N-to-C); structure input = backbone geometry only (Ca-Ca distances, relative Ca-Ca-Ca frames, backbone dihedrals), not tokens|52.4% native sequence recovery on native backbones (vs 32.9% for Rosetta); trained on PDB assemblies (as of Aug 2021, X-ray/cryoEM <= 3.5 A, < 10k residues) with backbone-noise augmentation (checkpoints v_48_002/010/020/030 = noise levels); multichain and symmetry aware (positionally coupled decoding, fixable residues); open code + weights: GitHub dauparas/ProteinMPNN; Science 378:49-56, doi 10.1126/science.add2187 (bioRxiv 2022.06.03.494563)|
|ANTIFOLD|2024|ESM-IF1 GVP-Transformer (142M params) fine-tuned for antibodies; same encoding as ESM-IF: structure = backbone N/Ca/C coordinates -> GVP node/edge features (not tokens), sequence = 33-token ESM alphabet|antibody-specific inverse folding: fine-tuned on ABodyBuilder2-predicted structures from OAS (1 pass) then solved SAbDab structures (early stopping); span masking + random-residue masking + CDR-weighted masking (3:1) + layer-wise LR decay; CDRH3 amino-acid recovery 60% on experimental test set (vs 43% ESM-IF1, 56% AbMPNN), other CDRs 75-84%, FR 87-94%; zero-shot binding-affinity prediction (anti-lysozyme DMS); works on AlphaFold-modeled structures, nanobodies, Ab-Ag complexes, IMGT-defined CDR regions; code + weights GitHub oxpig/AntiFold; Humphreys et al., arXiv 2405.03370, Bioinformatics Advances 5(1):vbae202 (2025)|

To add: LigandMPNN

## Tokenizations

|model|tokens|details|comment|
|--|--|--|--|
|ProtBERT|30 tokens: 20 aa + X U B Z O + 5 specials|ACDEFGHIKLMNPQRSTVWY + XUBZO (ids 25-29) + "[PAD]"=0 "[UNK]"=1 "[CLS]"=2 "[SEP]"=3 "[MASK]"=4 (same 30-token vocab on HF as ProtBert-BFD, see IgBert row)|uppercase only, space-separated ("P R T ..."), one token per residue; rare aa U/Z/O/B mapped to X in the training data; wrapped as [CLS] seq [SEP], right-padded with [PAD] + attention mask|
|esm-1|20 aa + XBUZO (nonstandard or unk), dot for gaps?|ACDEFGHIKLMNPQRSTVWY + XBUZO + . - + "\<null_0>" "\<pad>" "\<eos>" "\<unk>" "\<cls>" "\<mask>" "\<sep>"||
|esm-1b|20 aa + XBUZO (nonstandard or unk), dot for gaps?|ACDEFGHIKLMNPQRSTVWY + XBUZO + . - + "\<pad>" "\<eos>" "\<unk>" "\<cls>" "\<mask>" "\<null_1>"||
|ProtT5|20 aa + X (unknown) + special tokens; rare aa U/Z/O/B mapped to X|ACDEFGHIKLMNPQRSTVWY + X + "\<pad>"=0 "\</s>"=1 "\<unk>"=2 + \<extra_id_0>..\<extra_id_99> sentinels|uppercase only (do_lower_case=False); space-separated ("P R T E I N O") so each residue is one token inside the 32,100-token T5 SentencePiece vocab, plus trailing \</s>; masking is T5-style span corruption via the \<extra_id_*> sentinels, there is no [MASK] token|
|AntiBERTy|25 tokens: 20 aa + 5 specials|ACDEFGHIKLMNPQRSTVWY (ids 5-24) + "[PAD]"=0 "[UNK]"=1 "[CLS]"=2 "[SEP]"=3 "[MASK]"=4|one token per residue (plain string read char-by-char, no sub-word splitting); wrapped as [CLS] seq [SEP]; right-padded with [PAD] to longest in batch + attention mask; max 512 positions = 510 residues; uppercase only, anything outside the 20 aa becomes [UNK]; masked residues written as "_" in inputs, mapped to [MASK]|
|esm-1v|20 aa + XBUZO (nonstandard or unk), dot for gaps?|ACDEFGHIKLMNPQRSTVWY + XBUZO + . - + "\<pad>" "\<eos>" "\<unk>" "\<cls>" "\<mask>"||
|ESM2|20 canonical aa, plus `X` (unknown), `B` (Asx), `Z` (Glx), `U` (selenocysteine), `O` (pyrrolysine), `.`/`-` for gaps; anything else falls back to `<unk>`.|ACDEFGHIKLMNPQRSTVWY + XBUZO + . - + "\<cls>" "\<pad>" "\<eos>" "\<unk>" "\<null_1>" "\<mask>"|The vocabulary has **33 tokens**, identical to ESM-1b UniRef50.|
|AbLang-1|20 aa + X + * + special tokens|ACDEFGHIKLMNPQRSTVWY + X + * + "[PAD]" "[UNK]" "[CLS]" "[SEP]" "[MASK]"|one token per residue, uppercase, space-separated; * marks missing residues to restore|
|ProteinBERT|26 tokens: 20 aa + U + X + OTHER + START/END/PAD|ACDEFGHIKLMNPQRSTVWY + U + X + '\<OTHER>' '\<START>' '\<END>' '\<PAD>'|one token per residue; each sequence wrapped as \<START> seq \<END>, padded with \<PAD>; \<OTHER> = completely unknown residue|
|ProteinMPNN|21 aa tokens (20 aa + X) + mask/pad specials|ACDEFGHIKLMNPQRSTVWYX + "[MASK]" "[PAD]"|one token per residue; structure is NOT tokenized: backbone coordinates featurized as Ca-Ca distance edges (RBF), relative Ca-Ca-Ca frames and backbone dihedrals; positions to design are masked and decoded autoregressively in random order, fixed residues given as context tokens|
|ESM-IF|seq 33 ESM tokens; structure not tokenized|seq: ACDEFGHIKLMNPQRSTVWY + XBUZO + . - + "\<cls>" "\<pad>" "\<eos>" "\<unk>" "\<mask>" (ESM-1b alphabet, 33 tokens)|one token per residue for the autoregressive decoder; structure NOT tokenized: backbone N/Ca/C coordinates -> graph node/edge features (distances, relative frames, dihedral angles) processed by 4 GVP layers, then the 16-layer transformer decoder cross-attends and decodes|
|ESM-C|33 tokens, same alphabet as ESM-2|ACDEFGHIKLMNPQRSTVWY + XBUZO + . - + "\<cls>" "\<pad>" "\<eos>" "\<unk>" "\<null_1>" "\<mask>"|EsmSequenceTokenizer; one token per residue; context up to 2048 (vs 1024 for ESM-2)|
|ESM3|3 tracks: sequence 33 + structure 4096+5 + function keywords|seq: ACDEFGHIKLMNPQRSTVWY + XBUZO + . - + "\<cls>" "\<pad>" "\<eos>" "\<unk>" "\<mask>" (33); struct: VQ-VAE 4096 codes + "\<mask>" "\<eos>" "\<bos>" "\<pad>" "\<chainbreak>"; func: GO/InterPro keywords + "\<lsh:i>" "\<pad>" "\<motif>" "\<unk>" "\<none>"|generative masked LM over all tracks; per-residue structure codes, multi-hot function annotations|
|AbLang-2|vocab_size 37: 20 aa + X Z B J U O + . * - ? + 7 specials|ACDEFGHIKLMNPQRSTVWY + XZBJUO + . * - ? + "\<pad>" "\<cls>" "\<eos>" "\<unk>" "\<mask>" "\<null>" "\|"|one token per residue; paired input = VH + \| + VL; * = missing residue|
|IgBert|30 tokens: 20 aa + X U B Z O + 5 specials|ACDEFGHIKLMNPQRSTVWY + XUBZO (ids 5-29) + "[PAD]"=0 "[UNK]"=1 "[CLS]"=2 "[SEP]"=3 "[MASK]"=4|same vocab as ProtBert-BFD on HF; BertTokenizer, do_lower_case=False; one token per residue from space-separated input ("V Q L ..."), no sub-word splitting, anything outside the vocab becomes [UNK]; unpaired input wrapped as [CLS] seq [SEP]; paired input = [CLS] heavy [SEP] light [SEP] ("H H ... [SEP] L L ..."); right-padded with [PAD] + attention mask; MLM corruption: 15% of tokens selected, 80% -> [MASK], 10% random token, 10% unchanged|
|nanoBERT|25 tokens: 20 aa + 5 specials|ACDEFGHIKLMNPQRSTVWY (ids 5-24) + "\<s>"=0 "\<pad>"=1 "\</s>"=2 "\<unk>"=3 "\<mask>"=4; vocab.json + merges.txt with no merges (single chars only), RoBERTa-style tokenizer|one token per residue, plain string read char-by-char ("EV\<mask>LVES..."), no space separation, no sub-word splitting; wrapped as \<s> seq \</s>, padded with \<pad>; no X/U/B/Z/O in vocab, anything outside the 20 aa becomes \<unk>; max 202 positions = 200 residues + \<s> \</s>|
|ProstT5|seq: 20 aa + X; struct: 20 3Di letters; + T5 specials|seq: ACDEFGHIKLMNPQRSTVWY + X (UZOB mapped to X) + struct: 20 Foldseek 3Di states cast to lowercase + "\<pad>"=0 "\</s>"=1 "\<unk>"=2 + \<extra_id_*> sentinels + "\<AA2fold>" / "\<fold2AA>" direction prefixes; T5Tokenizer (spiece.model, ProstT5 vocab_size 150)|both modalities space-separated, one token per residue (AA) or per structure state (3Di), uppercase AA / lowercase 3Di, do_lower_case=False; rare aa U/Z/O/B -> X; masking is T5-style span corruption via \<extra_id_*> sentinels; prepend \<AA2fold> (AA->3Di) or \<fold2AA> (3Di->AA)|
|ProSST|seq 25 tokens + struct K quantized tokens|seq: ACDEFGHIKLMNPQRSTVWY (ids 3-22) + "\<pad>"=0 "\<cls>"=1 "\<eos>"=2 "\<unk>"=23 "\<mask>"=24 (EsmTokenizer); struct: K=2048 discrete tokens from GVP+k-means quantizer, ss_vocab_size 2051 incl. specials (K=20/128/512/1024/2048/4096 per checkpoint)|one token per residue; structure tokens computed from PDB by PdbQuantizer (GVP encoder of residue local environment, then k-means); input = AA seq + structure token seq, max 2048; MLM 15% masked (80/10/10); disentangled relative-position attention over aa/pos/ss pairs|
