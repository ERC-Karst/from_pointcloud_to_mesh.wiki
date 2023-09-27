# Cloud cleaning 

## Clean up noise caused by the operator in CloudCompare
1. Use plugin/CANUPO/classify. The classyfier must be trained first (Made by Tanguy on the cave Cascade de Motiers)
* Import the classifier. D:/ScanLeica/ people_bedrock_classifier_10082023_strict_on_bedrock
* Select "subsample cloud = 0.05"
2. Separate the point cloud into two classes. Edit/Scalar fields/Split cloud (integer values)  (Be careful to select the general point cloud and not the subsample)
3. Select "class #2" in the DB Tree for the next step.
