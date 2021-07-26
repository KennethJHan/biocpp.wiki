# BioCpp
Bioinformatics Library for C++

## Installation
```bash
$ cmake CMakeLists.txt -B {folder to build} (-G "MinGW Makefiles")
$ make
$ {folder to build}/biocpp_test(.exe)
```

## Methods
```cpp
#include <biocpp/biocpp.h>

class MolSeq {
 private:
  string sequence_;
  char mol_type_;

 public:
  explicit MolSeq(string sequence, char mol_type);
  string get_sequence();
  char get_mol_type();
  MolSeq transcribe();
  MolSeq back_transcribe();
  MolSeq translate();
  MolSeq complement();
  MolSeq reverse();
  MolSeq reverse_complement();
  int* count_nucleotide();
  float calc_gc_content();
  vector<int> find_motif(string motif);
};

int calc_hamming_dist(string str1, string str2);
vector<string> read_txt(string txt_path);
map<string, string> read_fasta(string fasta_path);
```

## References
1. [GoogleTest](https://google.github.io/googletest/)
2. [Rosalind](http://rosalind.info)
3. [BioC++](http://biocpp.sourceforge.net)
4. [Biopython](https://biopython.org)