        //returns argument candidates using the higher-order pruning.
	public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
	{
		List<NLPNode> argumentCandidates = new ArrayList<NLPNode>();
		NLPNode current = nodes[predicateID], previous = null;
		NLPNode predicate = nodes[predicateID];
		//get entire subtree dependents
		for (NLPNode node : current.getSubNodeList()) {
				if (!node.equals(predicate)) {
						argumentCandidates.add(node);
				}
		}
		
		//ancestors
		while (current != null) {
			previous = current;
			current = current.getDependencyHead();
			for (NLPNode node : current.getDependentList()) {
				if (!node.equals(predicate) && !argumentCandidates.contains(node)) {
						argumentCandidates.add(node);
				}
			}
		}
	    return argumentCandidates;
	}