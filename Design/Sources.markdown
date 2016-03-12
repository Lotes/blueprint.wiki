# Sources

* atomic types are neurons, buttons, randoms, sliders
* sources have an output which will be forwarded as input to outgoing edges
* it can also compute an output >= 0

	class Neuron extends [...] implements Source, [...] {
		float GetOutput() { return ...; }
		float ComputeOutput() {
			float input = this.getInput(); //Neuron is also a destination
			return input > this.threshold ? Math.min(this.maximum, input - this.threshold) : 0;
		}
	}


