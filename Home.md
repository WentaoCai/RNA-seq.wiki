Welcome to the RNA-seq wiki!
cufflinks使用：

cufflinks -p 8  -G Bos_taurus.UMD3.1.85.all.gtf -M mask_ncRNA.gtf -g Bos_taurus.UMD3.1.85.all.gtf --min-frags-per-transfrag 0  --library-type fr-firststrand   -o ./cufflinks/HP3 HP_3.bam

PS: --max-bundle-frags  拼接高表达量基因，会卡，耗内存，能卡好几天

cuffmerge/cuffcompare:

find . -name transcripts.gtf > assemble.txt
cuffmerge -g Bos_taurus.UMD3.1.85.all.gtf -s genome_nuohe.fasta -p 8 assemble.txt
cuffcompare -i gft_out_list.txt -r bosgenome.gtf
cuffmerge和cuffcompare区别：
cuffcompare只有A、B两条转录本结构相同的时候，才将A、B合并。而cuffmerge是A、B某些部分互相overlap，就将它俩合并。cuffmerge再做合并的时候，是把overlap的transfrag重新调用了cufflinks，合成一个transfrag。另外，cuffmerge可以带上参考注释有参考的进行合并，而cuffcompare不能如此。
确切的说：cuffcompare找到的转录本多，适合寻找新转录本；cuffmerge合并的准确，适合已知mRNA定量

cuffdiff:

cuffdiff -o diffout -b /diskc/zhouch/cai/genome_nuohe_bowtie2/genome_nuohe.fasta --library-type fr-firststrand -M ../mask_ncRNA.gtf -p 8 -L HP,LP --FDR 0.05 -u merged_asm/merged.gtf ../HP1.sort.bam,../LP3.sort.bam,../HP3.sort.bam ../LP1.sort.bam,../LP2.sort.bam,../HP2.sort.bam


cuffquant:

cuffquant -p 10 --library-type fr-firststrand -u -o lncRNA_length_exon lncRNA.length_exon.gtf ../../HP1.sort.bam ../../LP3.sort.bam ../../HP3.sort.bam ../../LP1.sort.bam ../../LP2.sort.bam ../../HP3.sort.bam

 

cuffnorm:

cuffnorm -p 10 --library-type fr-firststrand -o cuffnorm lncRNA.length_exon.gtf ../../HP1.sort.bam,../../LP3.sort.bam,../../HP3.sort.bam ../../LP1.sort.bam,../../LP2.sort.bam,../../HP3.sort.bam