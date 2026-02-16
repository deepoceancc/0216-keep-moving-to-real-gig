# 0216-keep-moving-to-real-gig
dulicated before missing 
— Standardize Column Names
df.columns = df.columns.str.lower().str.strip().str.replace(" ", "_")

df['customername'] = df['customername'].str.strip().str.lower()
df['country'] = df['country'].str.strip().str.lower()
df['territory'] = df['territory'].str.strip().str.lower()
check 
df[['customername', 'country', 'territory']].head(10)
df['orderdate']=pd.to_datetime(df['orderdate'],errors='coerce')
print(df['orderdate'].dtypes)
####
Day 4 — Key Tasks
1️⃣ Summarize numeric columns
Example with your data
# Total sales
total_sales = df['sales'].sum()
1️⃣ Count values (categorical insights)
# Number of orders per country
orders_per_country = df['country'].value_counts()
print("Orders per Country:\n", orders_per_country)

# Top 10 customers by number of orders
top_customers = df['customername'].value_counts().head(10)
print("\nTop 10 Customers by Orders:\n", top_customers)
