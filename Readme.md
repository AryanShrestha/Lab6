# Lab 6 – Association Rule Mining with Apriori and FP-Growth

## Purpose of the Lab
This lab explores how association rule mining techniques can uncover meaningful co-purchase patterns from transactional retail data. Using the Apriori and FP-Growth algorithms, the lab demonstrates how to identify frequent itemsets, generate association rules, and visualize patterns using Seaborn. The goal is to understand how retailers can leverage these insights for decision-making such as cross-selling, promotions, product placement, and inventory management.

## Key Insights from the Analysis
- **Frequent Itemsets:**  
  Both Apriori and FP-Growth discovered similar high-support item combinations, showing consistent purchasing patterns in the dataset. FP-Growth produced slightly more itemsets due to its ability to mine deeper combinations efficiently.

- **Association Rules:**  
  Strong rules with high lift revealed meaningful relationships between products—for example, items commonly bought together as part of gift sets or party-related purchases. These rules are actionable for retail strategies such as product bundling and checkout recommendations.

- **Algorithm Performance:**  
  FP-Growth was significantly faster than Apriori because it avoids repeated dataset scans and uses a compressed FP-tree structure. Apriori was slower and generated fewer rules at the same thresholds, reinforcing FP-Growth's advantage for larger datasets.

- **Visual Insights:**  
  Heatmaps revealed strong item co-occurrence patterns, while scatter plots of confidence vs. lift helped identify the most reliable and impactful rules.

## Challenges and Decisions
- **Data Cleaning:**  
  The raw dataset contained missing values, duplicate rows, and non-product entries. These were removed to avoid distortions in frequency counts and rule metrics.

- **Threshold Selection:**  
  Choosing `min_support` and `min_confidence` required experimentation.  
  - Too low → very long runtimes and thousands of irrelevant rules.  
  - Too high → meaningful patterns disappeared.  
  Final values were chosen to balance performance and interpretability.

- **Algorithm Considerations:**  
  Apriori became slow as the number of unique items increased. FP-Growth handled the dataset much more efficiently, confirming its strength for large-scale frequent pattern mining.

- **Visualization Decisions:**  
  Only the top-N items and itemsets were visualized to keep charts readable and focused on the most important insights.

## Summary
Overall, the lab demonstrated how association rule mining can reveal hidden shopping behaviors and provide actionable insights. Apriori and FP-Growth both produced valuable patterns, but FP-Growth delivered superior speed and coverage. The combination of itemset mining, rule generation, and visual analytics offers a strong foundation for real-world retail applications.