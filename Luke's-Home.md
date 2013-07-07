Welcome to the luke wiki!

This page summarizes the features of the tool.

Luke is Lucene Indexing Toolbox created by Andrzej Bialecki. The tools solves the need of a Lucene / Solr engineer to have a deep view into what is actually stored in the index and get insight into the index stats.

The tool has evolved into a plugginable framework. One of the notable plugins is the one allowing you to read a Lucene indix stored in HDFS (Hadoop Distributed File System).

In the current 4.3.0 version (this project) the following plugins are available:
1. Analyzer tool: Tool for analyzing analyzers, by Mark Harwood.
2. Hadoop plugin: Open indexes located on any filesystem supported by Hadoop (0.20.1).
3. Scripting Luke: JavasSript interactive shell powered by Rhino.
4. Custom Similarity: plugin for designing custom similarity, powered by Rhino.
5. Vocabulary Analysis Tool: Tool for showing indexe's vocabulary growth, by Mark Harwood.
6. Zipf distributions: Tool for showing term popularity distributions, by Mark Harwood.
