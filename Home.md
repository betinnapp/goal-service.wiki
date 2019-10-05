Welcome to the goal-service wiki!


GET /goal/types

No auth needed 

```JSON
[
    {
        "id": null,
        "type": null,
        "name": null,
        "interestRate": null,
        "minInvestmentMonthTime": null,
        "interest": [
            {
                "id": null,
                "startMonth": null,
                "finalMonth": null,
                "aliquot": null
            }
        ]
    }
]
```

GET /goal/list

```JSON
[
    {
        "id": null,
        "name": null,
        "monthlyIncome": null,
        "depositTotal": null,
        "balance": null,
        "tax": null,
        "profit": null,
        "goal": null,
        "duration": null,
        "startDate": null,
        "lastUpdateDate": null,
        "investmentType": {
            "id": null,
            "type": null,
            "name": null,
            "interestRate": null,
            "minInvestmentMonthTime": null,
            "interest": [
                {
                    "id": null,
                    "startMonth": null,
                    "finalMonth": null,
                    "aliquot": null
                }
            ]
        },
        "status": null
    }
]
```