## Hash table

* [A blog entry on why Hash table is efficient](http://hughewilliams.com/2012/10/01/five-myths-about-hash-tables/). 
* [djb2](http://www.cse.yorku.ca/~oz/hash.html) hashing algorithm.
* [Example implementation of hash table](http://www.algolist.net/Data_structures/Hash_table/Chaining).

### hashMap class

```C++
class hashMap
{
private:
  linkedHashEntry **table;
public:
  unsigned long int hash(const std::string );
  void put(std::string str, unsigned int file);
  int get(std::string str);
  hashMap()
  {
    table = new linkedHashEntry*[SIZE];
    if(!table)
      {
	std::cout<<"Not sufficient memory"<<std::endl;
	exit(EXIT_FAILURE);
      }
    for(int i = 0; i< SIZE; i++)
      table[i] = NULL;
  }
  
};
```

### linkedHashEntry class

```C++
class linkedHashEntry
{
private:
  std::string str;
  filecount * fileList;
  linkedHashEntry * next;
public:
  std::string getStr();
  filecount* getFileList();
  void setStr(std::string st);
  linkedHashEntry* getNext();  
  void setNext(linkedHashEntry *next);
  linkedHashEntry()
  {
    str="";
    fileList = new filecount[numFiles];
    next = NULL;
  }
  void change(std::string st, unsigned int file);
  void fileIncrease(unsigned int file);

};
```

### filecount Class

```C++
class filecount
{
private:
  unsigned int index;
  unsigned int count;
public:
  filecount()
  {
    count = 0;
  }
  void increase();
  int ret_count();
};
```