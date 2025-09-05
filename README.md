## 1) Insert a new company document for "Tesla" in Bangalore with base = 29 LPA.Insert a new company document for "Tesla" in Bangalore with base = 29 LPA.

```js
db.companies.insertOne({
  name: "Tesla",
  location: "Bangalore",
  salaryBand: { base: 29, bonus: 4, stock: 6 },
  hiringCriteria: { 
    cgpa: 7.0, 
    skills: ["DSA", "Python", "Distributed Systems"], 
    experience: "1-2 years" 
  },
  interviewRounds: [
    { round: 1, type: "aptitude" },
    { round: 2, type: "Technical" },
    { round: 3, type: "HR" }
  ],
  benefits: ["Relocation", "WFH"],
  headcount: 800
});
```




## 2) Insert multiple new companies at once (add "Stripe" and "Coinbase").

```js
db.companies.insertMany([
  { name: "Stripe", location: "pune", salaryBand: { base: 85, bonus: 5, stock: 12 } },
  { name: "Coinbase", location: "ahmedabad", salaryBand: { base: 40, bonus: 5, stock: 30 } }
])
```



## 3) Find all companies.
```js
db.companies.find()
```

## 4) Find one company (findOne()) in Bangalore.
```js
db.companies.findOne({ location: "Bangalore" })
```


## 5) Find companies offering base > 30 LPA.

```js
db.companies.find({ "salaryBand.base": { $gt: 30 } })

```


## 6) Find companies in Hyderabad.

```js
db.companies.find({ location: "Hyderabad" })
```

## 7) Find companies requiring CGPA >= 8.0.

```js
db.companies.find({ "hiringCriteria.cgpa": { $gte: 8.0 } })
```


## 8) Find companies that list "System Design" in skills.

```js
db.companies.find({"hiringCriteria.skill" :" system Design})
```

## 9) Find companies that offer "Relocation".
```js
db.companies.find({"benifites" : "Relocation"})
```

## 10) Find companies with stock >= 15 LPA.

```js
db.companies.find({"salaryBand.stock" : {$gte : 15}})
```

## 11) Find companies with at least 4 interview rounds.
```js
db.companies.find({"interviewRounds.3" {$exists : true}})

```


## 12) Find companies with headcount > 5000.
```js
db.companies.find({"headcount" : {$gte : 500}})

```

## 13) Insert a company with only name and location.

```js
db.companies.findOne({name:"Amazon" , location : "Hyderabad" })

```

## 14) Update Amazon’s bonus to 6.

```js
db.companies.updateOne(
  { name: "Amazon" },
  { $set: { "salaryBand.bonus": 6 } }
)
```

## 15) Update all companies in Hyderabad to add benefit = "Free Snacks".

```js
db.companies.updateMany(
    {location : "Hyderabad"},
    {$set: {"benefit": "Free Snacks"}}
)
```

## 16) Add skill "Python" to Google’s criteria.

```js
db.companies.updateOne(
  { name: "Google" },
  { $addToSet: { "hiringCriteria.skills": "Python" } }
)

```

## 17) Remove "Gym" from Microsoft benefits.

```js
db.companies.updateOne(
  { name: "Microsoft" },
  { $pull: { benefits: "Gym" } }
)
```

## 18) Replace entire salaryBand for Netflix.
```js
db.companies.updateOne(
  { name: "Netflix" },
  { $set: { salaryBand: { base: 40, bonus: 8, stock: 20 } } }
)
```

## 19) Delete company "Infosys".

```js
db.companies.deleteOne({
    name : "infosys"
})

```


## 20) Delete all companies with base < 10.
```js
db.companies.deleteMany(
    db.companies.deleteMany({ "salaryBand.base": { $lt: 10 } })
    )
```


## 21) Use $set to add a new field isTopTier: true for Google.

```js
db.companies.updateOne(
  { name: "Google" },
  { $set: { isTopTier: true } }
)
```


## 22) Use $inc to increase Amazon’s stock by 2.

```js
db.companies.updateOne(
  { name: "Amazon" },
  { $inc: { "salaryBand.stock": 2 } }
)

```


## 23) Use $rename to rename field headcount → employeeCount

```js
db.companies.updateMany({}, { $rename: { headcount: "employeeCount" } })
```

## 24) Use $unset to remove "bonus" from salaryBand. 

```js
db.companies.updateMany({}, { $unset: { "salaryBand.bonus": "" } })
```

## 25) Insert 5 dummy companies with minimal fields.

```js
db.companies.insertMany([
  { name: "codinggita1" },
  { name: "codinggita2" },
  { name: "codinggita3" },
  { name: "codinggita4" },
  { name: "codinggita5" }
])
```

## 26) Delete all dummy companies.

```js
db.companies.deleteMany({ name: { $regex: /^codinggita/ } })

```


## 27)Find all companies, project only name and salaryBand.
```js
db.companies.find({}, { name: 1, salaryBand: 1 })

```



## 28) Find all companies, exclude _id.

```js
db.companies.find({}, { _id: 0, name: 1, location: 1 })

```

## 29) Find only name and benefits for Microsoft.

```js
db.companies.find({ name: "Microsoft" }, { name: 1, benefits: 1 })

```


## 30) Count all companies in Bangalore.

```js
db.companies.countDocuments({ location: "Bangalore" })
```


## 31) Count all companies requiring CGPA >= 7.0.

```js
db.companies.countDocuments(
  { "hiringCriteria.cgpa": { $gte: 7.0 } }
)
```


## 32) Get distinct locations.

```js
db.companies.distinct("location")
```

## 33) Get distinct benefits offered.

```js
db.companies.distinct("benefits")
```


## 34) Check if any company offers stock = 20.
```js
db.companies.findOne({ "salaryBand.stock": 20 });
```

## 35) Insert company with nested object { perks: { transport: true } }.

```js
db.companies.insertOne({
  name: "Infosys",
  location: "Pune",
  salaryBand: { base: 10, bonus: 2, stock: 1 },
  perks: { transport: true },
  headcount: 1200
});
```

## 36) Push new round { round: 5, type: "CTO Interview" } to Meta.

```js
db.companies.updateOne(
  { name: "Meta" },
  { $push: { interviewRounds: { round: 5, type: "CTO Interview" } } }
)
```

## 37) Pull "HR" round out of Amazon’s rounds.

```js
db.companies.updateOne(
  { name: "Amazon" },
  { $pull: { interviewRounds: { type: "HR" } } }
)

```

## 38) Add "Health Insurance" only if not present in Swiggy benefits.

```js
db.companies.updateOne(
  { name: "Swiggy" },
  { $addToSet: { benefits: "Health Insurance" } }
)
```

## 39) Increase base salary by 2 for all companies in Bangalore.

```js
db.companies.updateMany(
  { location: "Bangalore" },
  { $inc: { "salaryBand.base": 2 } }
)
```


## 40) Delete all companies in "Delhi" (if any exist).

```js
db.companies.deleteMany({ location: "Delhi" })
```

## 41) Find companies with base between 25–35.
```js
db.companies.find({ "salaryBand.base": { $gte: 25, $lte: 35 } })
```

## 42) Find companies where stock < 10.
```js
db.companies.find({ "salaryBand.stock": { $lt: 10 } })
```


## 43) Find companies with bonus > 5 AND stock > 10.
```js
db.companies.find({ "salaryBand.bonus": { $gt: 5 }, "salaryBand.stock": { $gt: 10 } })
```

## 44) Find companies with base >= 30 OR stock >= 12.
```js
db.companies.find({
  $or: [
    { "salaryBand.base": { $gte: 30 } },
    { "salaryBand.stock": { $gte: 12 } }
  ]
})
```


## 45) Find companies NOT requiring "OS".
```js
db.companies.find({ "hiringCriteria.skills": { $ne: "OS" } })
```

## 46) Find companies requiring at least one skill from ["Java", "C++"].

```js
db.companies.find({ "hiringCriteria.skills": { $in: ["Java", "C++"] } })
```

## 47) Find companies requiring BOTH "DSA" and "System Design".
```js
db.companies.find({ "hiringCriteria.skills": { $all: ["DSA", "System Design"] } })
```

## 48) Find companies not offering WFH.
```js
db.companies.find({ benefits: { $ne: "WFH" } })
```

## 49) Find companies with > 3 benefits.
```js
db.companies.find({ benefits: { $exists: true, $size: { $gt: 3 } } })
```

## 50) Find companies with exactly 4 interview rounds.
```js
db.companies.aggregate([
  { $project: { name: 1, benefitCount: { $size: "$benefits" } } },
  { $match: { benefitCount: { $gt: 3 } } }
])
```

## 51) Find companies where employeeCount > 2000.
```js

```