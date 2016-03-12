# Simulations

* simulations have several phases:
	1. compute the output of each edge + apply changes
	2. compute edge weights + apply changes
	3. aggregate destination inputs + apply changes
	4. compute destination output + apply changes
* Example code:

	//PROBLEM: What about neurons? They need the CURRENT input for the output!
	public void Step(ModuleInstance instance) {
		//1. update edge output + 2. update edge weights
		Map<Edge, float> edgeInputs = new Map<Edge, float>();
		Map<Edge, float> edgeOutputs = new Map<Edge, float>();
		Map<Edge, float> edgeWeights = new Map<Edge, float>();
		for(Edge edge: instance.getEdges()) {
			float input = edge.getSourceInput(edge.getIngoingEdges());
			edgeInputs.put(edge, input);
			edgeWeights.put(edge, edge.ComputeWeight(input));
			edgeOutputs.put(edge, edge.ComputeOutput(edge.getSource().getOutput()));
		}
		for(Edge edge: instance.getEdges()) {
			edge.setInput(edgeInputs.get(edge));
			edge.setWeight(edgeWeights.get(edge));
			edge.setOutput(edgeOutputs.get(edge));
		}
		//3. aggregate destinations inputs
		Map<Destination, float> destinationInputs = new Map<Destination, float>();
		for(Destination destination: instance.getDestinations()) {
			float input = destination.getSourceInput(destination.getIngoingEdges());
			destinationInputs.put(destination, input);
		}
		for(Destination destination: instance.getDestinations())
			destination.setInput(destinationInputs.get(destination));
		//4. update source output
		Map<Source, float> sourceOutputs = new Map<Destination, float>();
		for(Source source: instance.getSources())
			sourceOutputs.put(source, source.ComputeOutput());
		for(Source source: instance.getSources())
			source.setOutput(sourceOutputs.get(source));
	}
 


