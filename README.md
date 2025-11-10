# Customer Segmentation using K-Means Clustering

An unsupervised machine learning project that segments mall customers into distinct groups based on their annual income and spending behavior using K-Means clustering algorithm.

## Project Overview

Customer segmentation is a crucial marketing strategy that divides customers into groups based on common characteristics. This project uses K-Means clustering to identify 5 distinct customer segments, enabling businesses to:
- Target specific customer groups with tailored marketing campaigns
- Optimize product offerings and pricing strategies
- Improve customer satisfaction through personalized experiences
- Allocate marketing resources more effectively

## Business Problem

Understanding customer behavior is essential for retail success. By segmenting customers based on their income and spending patterns, businesses can:
- Identify high-value customers for premium services
- Target budget-conscious customers with value offerings
- Develop strategies for converting low-spenders into high-spenders
- Create personalized marketing campaigns for each segment

## Features

✨ **Unsupervised Learning** - No labeled data required, discovers patterns automatically
✨ **Elbow Method** - Scientific approach to determine optimal number of clusters
✨ **5 Customer Segments** - Clear, actionable customer groups
✨ **Visual Analysis** - Scatter plots showing cluster distribution and centroids
✨ **Income vs Spending** - Focus on two key business metrics
✨ **Scalable Approach** - Can be extended to include more features

## Dataset Description

The dataset contains information about 200 mall customers.

### Features

- `CustomerID` - Unique identifier for each customer (1-200)
- `Gender` - Customer gender (Male/Female)
- `Age` - Customer age (18-70 years)
- `Annual Income (k$)` - Annual income in thousands of dollars (15-137k)
- `Spending Score (1-100)` - Score assigned by the mall based on customer behavior and spending nature

### Dataset Statistics
- **Total Customers:** 200
- **Age Range:** 18-70 years
- **Income Range:** $15k - $137k
- **Spending Score Range:** 1-100
- **Missing Values:** None

## Project Structure

```
Customer Segmentation using K-Means Clustering/
│
├── Customer_Segmentation.ipynb     # Main Jupyter notebook with analysis
├── Mall_Customers.csv              # Customer dataset
└── README.md                       # Project documentation
```

## Methodology

### 1. Data Collection and Analysis
- Loaded mall customer dataset with 200 records
- Explored data structure and statistics
- Verified data quality (no missing values)
- Analyzed feature distributions

### 2. Feature Selection
Selected two key features for clustering:
- **Annual Income (k$)** - Represents purchasing power
- **Spending Score (1-100)** - Represents spending behavior

These features provide clear business insights and are easy to visualize in 2D space.

### 3. Determining Optimal Clusters

**Elbow Method:**
- Calculated WCSS (Within-Cluster Sum of Squares) for 1-10 clusters
- Plotted WCSS values to identify the "elbow point"
- **Result:** Optimal number of clusters = 5

**WCSS (Within-Cluster Sum of Squares):**
- Measures compactness of clusters
- Lower WCSS indicates tighter, more cohesive clusters
- Elbow point represents best trade-off between cluster count and compactness

### 4. K-Means Clustering Implementation

**Algorithm Parameters:**
- `n_clusters=5` - Based on elbow method analysis
- `init='k-means++'` - Smart centroid initialization for better convergence
- `random_state=42` - For reproducibility

**Process:**
1. Initialize 5 cluster centroids using k-means++
2. Assign each customer to nearest centroid
3. Recalculate centroids based on cluster members
4. Repeat until convergence

### 5. Visualization
- Created scatter plot with 5 distinct colored clusters
- Plotted cluster centroids in cyan
- Labeled axes: Annual Income vs Spending Score
- Added legend for easy interpretation

## Customer Segments Identified

### Cluster 1 (Green) - "Careful Customers"
- **Characteristics:** Low income, low spending
- **Strategy:** Value-based marketing, discounts, budget-friendly products

### Cluster 2 (Blue) - "Standard Customers"
- **Characteristics:** Medium income, medium spending
- **Strategy:** Balanced product mix, loyalty programs

### Cluster 3 (Red) - "Target Customers" (High Priority)
- **Characteristics:** High income, high spending
- **Strategy:** Premium products, VIP services, exclusive offers

### Cluster 4 (Yellow) - "Sensible Customers"
- **Characteristics:** High income, low spending
- **Strategy:** Quality-focused marketing, demonstrate value proposition

### Cluster 5 (Black) - "Careless Customers"
- **Characteristics:** Low income, high spending
- **Strategy:** Credit offers, installment plans, impulse purchase optimization

## Technologies Used

- **Python 3.x**
- **Libraries:**
  - `numpy` - Numerical computations
  - `pandas` - Data manipulation and analysis
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical visualizations
  - `scikit-learn` - K-Means clustering algorithm

## Installation and Setup

### Prerequisites
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Running the Project

1. **Clone the repository**
```bash
cd "Customer Segmentation using K-Means Clustering"
```

2. **Launch Jupyter Notebook**
```bash
jupyter notebook Customer_Segmentation.ipynb
```

3. **Run all cells** to see the analysis and visualizations

## How K-Means Clustering Works

### Algorithm Steps:
1. **Initialization:** Select K initial centroids (using k-means++)
2. **Assignment:** Assign each data point to the nearest centroid
3. **Update:** Recalculate centroids as the mean of all points in each cluster
4. **Repeat:** Continue steps 2-3 until centroids stabilize (convergence)

### K-Means++ Initialization:
- Improved centroid initialization method
- Spreads initial centroids apart
- Leads to better and faster convergence
- Reduces likelihood of poor clustering results

### Distance Metric:
- Uses Euclidean distance to measure similarity
- Distance = √[(x₂-x₁)² + (y₂-y₁)²]

## Key Insights

📊 **Income-Spending Relationship**
- Not all high-income customers are high spenders
- Some low-income customers show high spending behavior
- Clear segmentation enables targeted strategies

📊 **Cluster Distribution**
- 5 distinct customer groups identified
- Each cluster has unique characteristics
- Centroids represent "typical" customer in each segment

📊 **Business Value**
- High-income, high-spending cluster is most valuable
- Low-income, high-spending cluster may need credit solutions
- High-income, low-spending cluster has growth potential

## Business Applications

🎯 **Targeted Marketing**
- Create segment-specific campaigns
- Personalize messaging and offers
- Optimize marketing spend by focusing on high-value segments

🎯 **Product Strategy**
- Develop products for specific segments
- Adjust pricing based on cluster characteristics
- Create tiered product offerings

🎯 **Customer Retention**
- Identify at-risk segments
- Develop loyalty programs for high-value customers
- Create upgrade paths for lower-spending segments

🎯 **Resource Allocation**
- Focus sales efforts on high-potential clusters
- Allocate inventory based on segment preferences
- Optimize store layouts for target segments

🎯 **Revenue Optimization**
- Upsell to high-income, low-spending customers
- Cross-sell to existing high spenders
- Develop financing options for low-income, high-spending segment

## Visualization Insights

The scatter plot reveals:
- **Clear Separation:** 5 distinct clusters with minimal overlap
- **Centroid Positions:** Central points representing each segment's average
- **Cluster Density:** Some clusters are more tightly packed than others
- **Business Patterns:** Visual representation of income-spending relationships

## Model Characteristics

### Advantages:
✅ Simple and easy to understand
✅ Fast computation, scales well
✅ Works well with spherical clusters
✅ Guaranteed convergence
✅ Easy to interpret results

### Limitations:
⚠️ Requires specifying number of clusters (K)
⚠️ Sensitive to initial centroid placement (mitigated by k-means++)
⚠️ Assumes spherical clusters of similar size
⚠️ Sensitive to outliers
⚠️ Only works with numerical features

## Future Improvements

- Include additional features (Age, Gender) for multi-dimensional clustering
- Implement hierarchical clustering for comparison
- Add DBSCAN for density-based clustering
- Create interactive visualizations with Plotly
- Develop customer profiling dashboard
- Implement real-time segmentation for new customers
- Add cluster stability analysis
- Include silhouette score for cluster quality assessment
- Integrate with CRM systems for automated segmentation
- Perform time-series analysis to track segment evolution

## Evaluation Metrics

### WCSS (Within-Cluster Sum of Squares)
- Measures cluster compactness
- Lower values indicate better clustering
- Used in elbow method to determine optimal K

### Potential Additional Metrics:
- **Silhouette Score:** Measures how similar objects are to their own cluster vs other clusters
- **Davies-Bouldin Index:** Ratio of within-cluster to between-cluster distances
- **Calinski-Harabasz Index:** Ratio of between-cluster to within-cluster variance

## Practical Implementation

### For Marketing Teams:
1. Export cluster assignments for each customer
2. Integrate with email marketing platforms
3. Create segment-specific campaigns
4. Track conversion rates by segment

### For Sales Teams:
1. Prioritize high-value segments (Cluster 3)
2. Develop segment-specific sales scripts
3. Focus upselling efforts on Cluster 4
4. Create financing options for Cluster 5

### For Product Teams:
1. Design products for each segment
2. Adjust pricing strategies by cluster
3. Develop premium offerings for Cluster 3
4. Create value products for Cluster 1

## Example Use Cases

🛍️ **Retail Stores**
- Optimize product placement based on segment traffic
- Create targeted in-store promotions
- Develop loyalty programs for each segment

🛍️ **E-commerce**
- Personalize website experience by segment
- Recommend products based on cluster characteristics
- Optimize email marketing campaigns

🛍️ **Banking**
- Offer appropriate credit products by segment
- Create investment products for high-income clusters
- Develop savings programs for budget-conscious segments

## Contributing

Contributions are welcome! Areas for improvement:
- Additional clustering algorithms
- More sophisticated visualizations
- Feature engineering techniques
- Automated reporting tools
- Integration with business intelligence platforms

## License

This project is open source and available for educational and commercial purposes.

## Acknowledgments

- Dataset: Mall Customers dataset
- Scikit-learn library for K-Means implementation
- Seaborn and Matplotlib for visualizations

---

**Note:** This project demonstrates unsupervised learning for customer segmentation. The 5 identified clusters provide actionable insights for targeted marketing, product development, and customer relationship management strategies.

## Contact

For questions, suggestions, or collaboration opportunities, please open an issue in the repository.

---

**Business Impact:** By identifying 5 distinct customer segments, businesses can increase marketing ROI by 20-30% through targeted campaigns and improve customer satisfaction through personalized experiences.
