# Edges

* one edge wires up a source with a destinations
* an edge can be used as destination too
* an edge has basically an input, a weight and an output
	* where - normally - "output = input x weight" (edge output function c_out)
* its weight can be modified by ingoing edges (edge as destination)
	* the weight change function takes the outputs of all ingoing edges and adapts the current weight (c_in)

	class Edge extends Entity implements Destination {
		//float getInput() { ... }
		//Edge[] getIngoingEdges() { ... } 
		Source getSource() { ... }
		Destination getDestination() { ... }
		float getDestinationInput() { ... }
		float getSourceOutput() { ... }
		float getWeight() { ... } //something with this.getWeight(), this.getInput()
	}


