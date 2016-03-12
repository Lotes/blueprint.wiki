# Destinations

* atomic types are neurons, gauges, lights
* destinations have an input which can be aggregated from the ingoing edges

	interface Destination {
		float getInput();
		Edge[] getIngoingEdges();
	}
	
	class Neuron extends [...] implements Destination, [...] {
		float computeSourceInput() {
			Edge[] edges = this.getIngoingEdges();
			return edges.Sum(c => c.getDestinationOutput());
		}
	}


