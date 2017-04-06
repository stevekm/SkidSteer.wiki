Some tasks that would be good to implement:

- fastq QC; FastQC, Krona plots, Kraken
- fastq -> sam -> bam alignment, sort, index; bowtie, bowtie2, bwa, samtools
- bam -> bedgraph; bedtools genomecov
- bedgraph -> bigwig; bedGraphToBigWig
- bam -> bed peaks calling; MACS2, HOMER
- bam IGV snapshots
- bed peaks motif finding; HOMER, MEME-CHIP
- bed peaks annotate; HOMER, R ChIPPeakAnno

Potential workflows:
## ChIP-Seq
- fastq 
  - FastQC
  - Kraken
  - Krona
- (fastq) -> bam
  - bowtie2
- (bam) -> bed
  - MACS2
- (bam) -> bedgraph
  - bedtools
- (bam) -> IGV Snapshots
  - IGV Snapshot Automator
- (bedgraph) -> bigwig
  - bedGraphToBigWig
- (bed) -> motifs
  - MEME-CHIP

### HOMER workflow
- (bam) -> tag dir
- (tagdir) -> bed
- (bed) -> motifs