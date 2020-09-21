Building and Running Walrus
----------------------------

- Added jar files from http://www.caida.org/tools/visualization/walrus/download/walrus-0.6.3.tar.gz
    - Must specify jar files in CLASSPATH
        - export CLASSPATH=mp.jar:antlrall-mod.jar:libsea.jar:.
        - The current directory, . is in the default classpath, but if using the -cp option will not include
          the current directory unless explicitly specified 
- To avoid installing jikes, you can do 'make -f Makefile.nodep' instead
- Java3D already comes preinstalled on Mac as version 1.3 in /System/Library/Java/Extensions/
- NoClassDefFoundError can occur if:
    - The class is not available in the Java Classpath
    - A start-up script is overriding the CLASSPATH environment variable
    - One of it's dependencies like a native library is not available
    - Static initialization failed
- Problems with older versions of Java3d and newer versions of JDK
    - Switched to JDK 1.6 to resolve this problem

File format for Walrus graphs
-----------------------------

- There are three object types: nodes, links, and paths
    - All have an implicitly defined ID
        - The ID's range, without gaps, from 0 to object_count - 1, where object_count is the total number of 
          objects of a particular type included in a file
        - In other words, the ID of a link or path is its index in its respective array
        - Nodes are special in that they are not not explicitly defined in a graph file, no information is 
          actually stored, or available, about the ultimate correspondence between nodes and ID's
            - The creator of the graph file must choose an ordering of the nodes and adhere to the ordering
              they have set when writing data about nodes to the file
            - For example, there could be three nodes A, B, and C with links from A to B and A to C and sizes
              123, 456, 789 respectively. The creator can order it so that A is node 0, B is node 1, and C is node 
              2. With this ordering, the creator would write to the file:

              ...
              @links=[
                  { @source=0; @destination=1; },
                  { @source=0; @destination=2; }
              ];
              ...
              @attributeDefinitions=[
                  {
                      @name=$size;
                      @type=int;
                      @default=;
                      @nodeValues=[
                          { @id=0; @value=123; },
                          { @id=1; @value=456; },
                          { @id=2; @value=789; }
                      ];
                      @linkValues=;
                      @pathValues=;
              },
              ...
 
- @links is an array of all connections between nodes
- Each attribute definition includes three lists in which the values of the attributes for nodes, links, and
  paths are provided
    - An attribute can be one of eight basic types: boolean, integer, float, double, string, triples of floats,
      triples of doubles, and enumerations
    - Can set a default value for an attribute
    - Attributes can be used to specify which nodes to hide by using boolean values
- Every graph file needs at least one spanning tree
    - A spanning tree must specify the root node and tree links
    - The attributes of the spanning tree will be the node labels that can appear on the graph when running Walrus
    - A spanning tree must cover all nodes i.e. cannot draw two separate trees in one Walrus graph

GitHub Pull Request
-------------------

- In order to prevent previous commits from showing up again in the pull request, the master branch should be
  rebased
    - Follow https://blog.bigbinary.com/2013/09/13/how-to-keep-your-fork-uptodate.html for instructions on how
      to keep the forked repository updated

Graph Generation
----------------

- To save memory and extra methods, follow the informal format that champagne.graph follows
    - After downloading the binary distribution from 
      http://www.caida.org/tools/visualization/walrus/#download
      champagne.graph can be found in the samples directory
- Store ASN, a list of its providers, and a list of its siblings in a tuple
    - Store that tuple in a list sorted by ascending ASN
- Topological sort so that no customer appears before its provider
- The customer cones file (at least for October 1st, 2017) contains a customer cone for every ASN listed in the
  relationships file
    - By sorting the customer cones file, I can match each line number with the index of the corresponding
      ASN tuple in my list
- Add links by searching for a provider in the topologically sorted list backwards
- Assign depth through a batch system with the initial ASN of each depth marked as a depth level separator
- Can label nodes with specified strings by file parsing
    - Then add another attribute with bool type for color selection to match desired nodes
    - Labels formatted as [asn]|[desired_label]
        - Ex: 3356|Level 3 Communications, Inc.
    - Should put label and selector name at the top for attribute names as # name: [label_name] [selector_name]
        - Ex: # name: organization_name top_provider
- When a customer must be assigned to a single provider, it should be the provider of greatest depth
    - If there are multiple providers of equal greatest depth, the provider with the largest customer cone 
      should be chosen
- Color should be specified with an integer value since it takes less memory than a Float3 or Double3 tuple
    - In order to color by that color attribute, select RGB in Color Scheme -> Node/Tree Link/Nontree Link Color 
      and then make sure the correct attribute in Display ->  Node/Tree Link/Nontree Link Color -> Color 
      Attribute is selected in the application
- Nodes and links can be hidden with an attribute that has a bool type
    - Then selecting that attribute in Color Scheme -> Node/Tree Link/Nontree Link Color -> Selection Attribute
      in the application will only display the ones with a True value
- Note: Rendering -> Update in the application is needed if you change displays or colors after the initial
  rendering

Dataset Assumptions
-------------------

- In general, it cannot be assumed that A's customer cone will fully contain B's customer cone where B is a 
  customer of A
- Cannot assume that the customer cone will contain all direct customers
    - Ex: 3491 is a provider of 2516, but 2516 does not appear in 3491's customer cone
- I have assumed that autonomous systems mentioned in the customer cones file and the autonomous relationships
  file are exactly the same so that if both were sorted by ascending ASN, they would match exactly
    - This is why I have made the assumption that I can match an index in the autonomous_systems list to 
      to the same exact autonomous system in the sorted customer_cones

Unfinished
----------

- Does not draw nontree links
    - Peer to peer links and provider-customer links (other than the provider of greatest depth) are not drawn
- Does not color nodes
    - Solution: parse a color file where lines are formatted as [asn]|[red_value]|[green_value]|[blue_value]
    - Then, create a list of strings for the corresponding node where the RGB value is calculated as
      ((R * 256) + G) * 256 + B
    - Use write_attribute with the list of strings for the node values
- The rendering of the graph with all provider-customer relationships (without orphans) requires extended 
  precision
    - When rendering the graph, output like "Switching to extended precision for subtree at node 28263" is 
      printed
    - Cannot tell what this means