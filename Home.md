Welcome to the Graph Isomorphism wiki!

Yes I am talking about this problem [Graph Isomorphism Problem Wiki](https://en.wikipedia.org/wiki/Graph_isomorphism_problem)

I think I have found a solution in polynomial time. I have not been able to find an example where it does not work. It is simply based on nested adjacency list representations of the graph replacing nodes ids with the edge cardinality of the vertices. Depth of the modified nested adjacent list representation should be the number of vertices in the graph.

Though I feel time complexity can be improved to O(N^2 * D * Log N) where D is the diameter of the graph.



The algorithm to check if two graphs are isomorphic. If the two graphs are isomorphic, this signature is exactly the same.

RunTime Complexity = O((N ^ 3) * log N).
Space Complexity = O(N);

I have not been able to find a example where it does not work. If you could find an example where it does not work, the First reporter will get $1000 USD. Algorithms work by generating the nested adjacency list of depth = number of nodes in the graph. A significant change is I have used the edge cardinality of the vertices instead of ids. So the signature is completely devoid of id and works only with the edge cardinality (number of nodes connected to a node) and signature of the connected nodes. 

I have been working so hard to find a negative example but have been unsuccessful.


Code in java file IsoMorphicGraphSignatureDP contains the method to generate the signature of the graph which is invariant
for all isomorphic graph. i.e if the two graphs are isomorphic, their signature will be exactly the same.


For Verification, it generates the random graphs for a specific number of vertices and edges and then generates the isomorphic graphs of the random graphs to test the correctness of algorithms.

You can serialize/deserialize the graphs in the adjacency list format using the serialize/deserialize methods in Graph.java .



Algorithm



@code

public class IsoMorphicGraphSignatureDPV2 extends IsoMorphicAlgo {

    @Override
    public String getNestedGraphSignature(Graph g) {
        String[] signature = new String[g.getVertices().size()];

        for (Vertex v: g.getVertices().values()) {
            signature[v.getId()] = getSelfSignature(v);
        }
        return serialize(signature, null);
    }
    @Override
    public HashMap<Integer, String> getVerticesSignature(Graph g) {
        HashMap<Integer, String> result = new HashMap<>();
        
        for (Vertex v: g.getVertices().values()) {
            result.put(v.getId(), getSelfSignature(v));
        }

        return result;
    }

    public String getSelfSignature( Vertex self) {
        HashMap<Integer, String> result = new HashMap<>();
        Graph g = self.getGraph();
        int numVertices = g.getVertices().size();
        String[] prevDepthSignature = new String[numVertices];
        String[] currDepthSignature = new String[numVertices];

        for (Vertex v : g.getVertices().values()) {
            prevDepthSignature[v.getId()] = getVertexSignatureSelf(v, self);
        }
        //Util.printArray(prevDepthSignature);
        for (int i = 1; i <= numVertices; i++) {
            for (Vertex v : g.getVertices().values()) {
                String[] signature = new String[v.getNumEdges()];
                int j = 0;
                for (Vertex u : v.getEdges().values()) {
                    signature[j] = prevDepthSignature[u.getId()];
                    j++;
                }
                currDepthSignature[v.getId()] = serialize(signature, prevDepthSignature[v.getId()]);
                if (i == numVertices) {
                    result.put(v.getId(), currDepthSignature[v.getId()]);
                }
            }
            prevDepthSignature = currDepthSignature;
            currDepthSignature = new String[numVertices];
        }

        return result.get(self.getId());
    }

    private String getVertexSignatureSelf(Vertex v, Vertex self) {
        String[] signature = new String[v.getNumEdges()];
        int i = 0;
        for (Vertex u : v.getEdges().values()) {
            if (u.getId() == self.getId())
                signature[i] = "self:"+u.getNumEdges();
            else
                signature[i] = Integer.toString(u.getNumEdges());
            i++;
        }
        if (v.getId() == self.getId())
            return serialize(signature, "self:"+v.getNumEdges());
        else
            return serialize(signature, v.getNumEdges() + "");
    }



    public String serialize(String[] signature, String signatureV) {
        //Util.printArray(rs);
        Arrays.sort(signature);
        StringBuilder sb = new StringBuilder();
        if (signatureV != null)
            sb.append(signatureV).append("=");
        sb.append("[");
        sb.append(String.join(",", signature));
        sb.append("]");
        String result = sb.toString();
        //return Util.getHashHex(result);
        return this.idGenerator.getID(result);
    }
}


