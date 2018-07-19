1. Stop solr.
1. Modify your solr/conf/schema.xml file, the xml block you are looking for starts with something like:

```xml
    <fieldType name="text" class="solr.TextField" omitNorms="false">
      <analyzer>
        <tokenizer class="solr.StandardTokenizerFactory"/>
        <filter class="solr.StandardFilterFactory"/>
        <filter class="solr.LowerCaseFilterFactory"/>
        <filter class="solr.PorterStemFilterFactory"/>
      </analyzer>
    </fieldType>
```
Change this line/block to:
```xml
    <fieldType name="text" class="solr.TextField" omitNorms="false">
      <analyzer>
        <tokenizer class="solr.StandardTokenizerFactory"/>
        <filter class="solr.StandardFilterFactory"/>
        <filter class="solr.LowerCaseFilterFactory"/>
        <filter class="solr.NGramFilterFactory" minGramSize="2" maxGramSize="15"/>
      </analyzer>

      <analyzer type="query">
        <tokenizer class="solr.StandardTokenizerFactory"/>
        <filter class="solr.StandardFilterFactory"/>
        <filter class="solr.LowerCaseFilterFactory"/>
      </analyzer>
    </fieldType>
```
3. (re)Start Solr and run `rake sunspot:solr:reindex`
4. Things should work

NOTE:

`minGramSize` and `maxGramSize` set the size of the substrings that you can search for.  2 - 15 means you can search for 2 letter substrings up to 15 letter substrings.  If you don't need to search for "fo" within "foo", you can adjust these ranges to suit your individual requirements.