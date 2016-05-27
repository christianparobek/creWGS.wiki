We want to investigate the contigs (presumably plasmids or plasmid chunks) that the blaKPC-3 gene is on. Need to do a multialignment in Mauve.

First, want to make sure all are in the same orientation. So downloaded `aliview` on my laptop... it's great! Reverse complemented the contigs, because most of them are in the RC orientation relative to interesting genes that they bear. 

```
# Reverse complemented in Aliview
aliview multifasta_for_mega_CRE_HK.fas

# Removed gaps
sed -i 's/-//g' multifasta_for_mega_CRE_HK_RC.fasta

# Then split the file 
csplit -z multifasta_for_mega_CRE_HK_RC.fasta '/>/' '{*}'

# Then rename the files to human-readable names
# Use the fasta header as the name
for file in `ls | grep xx`
do
mv "$file" "$(head -1 "$file" | sed 's/>//')"
done


```


