Start with a cleaned and filtered VCF. Then split it using this:

```
cd /proj/julianog/users/ChristianP/creWGS/ec/variants/
bash /proj/julianog/users/ChristianP/utils/vcfSplitter.sh ec.pass.vcf /proj/julianog/refs/EcNCTC9394/EcNCTC9394.fa indivcf
cd /proj/julianog/users/ChristianP/creWGS/kp/variants/
bash /proj/julianog/users/ChristianP/utils/vcfSplitter.sh kp.pass.vcf /proj/julianog/refs/KpMGH78578/KpMGH78578.fa indivcf
```

