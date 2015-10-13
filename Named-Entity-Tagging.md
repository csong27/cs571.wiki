Since this is a multi-class f1 score, we need to calculate the score for each class, then take the average (or actually weighted average based on size of class?). 


    public double getF1(NERNode[] gold, NERNode[] sys)
    {
        int len = gold.length;
        Map<String, Integer> tp_map = new HashMap<>();
        Map<String, Integer> fp_map = new HashMap<>();
        Map<String, Integer> fn_map = new HashMap<>();
        Set<String> label_set = new HashSet<>();
        String trueLabel, predLabel;

        for(int i = 0; i < len; i++){
            trueLabel = gold[i].getNamedEntityTag();
            predLabel = sys[i].getNamedEntityTag();
            label_set.add(trueLabel);
            label_set.add(predLabel);
            if(trueLabel.equals(predLabel)){    //true positive for true label
                if(tp_map.containsKey(trueLabel))   tp_map.put(trueLabel, tp_map.get(trueLabel) + 1);
                else    tp_map.put(trueLabel, 1);
            }
            else{
                //false negative for true label
                if(fn_map.containsKey(trueLabel))   fn_map.put(trueLabel, fn_map.get(trueLabel) + 1);
                else    fn_map.put(trueLabel, 1);
                //false positive for predicted label
                if(fp_map.containsKey(predLabel))   fp_map.put(predLabel, fp_map.get(predLabel) + 1);
                else    fp_map.put(predLabel, 1);
            }
        }
        double precision, recall, f1_score = 0;
        int tp, fn, fp;
        //sum up f1 score for each label
        for(String label: label_set){
            tp = tp_map.get(label);
            fn = fn_map.get(label);
            fp = fp_map.get(label);
            precision = tp / (tp + fp);
            recall = tp / (tp + fn);
            f1_score += 2 * (precision * recall) / (precision + recall);
        }
        //return averaged f1 score
        return f1_score / label_set.size();
    }