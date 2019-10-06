Welcome to the goal-service wiki!


GET /goal/types

No auth needed 

```JSON
[
    {
        "id": "765916a3-66ab-4f49-b022-68a56977c410",
        "name": "Nubank",
        "interestRate": 5.40,
        "minInvestmentMonthTime": 0,
        "interest": [
            {
                "id": "7da11dc2-c94c-453c-87c0-4b233c1a36f9",
                "startMonth": 0,
                "finalMonth": 6,
                "aliquot": 22.50
            },
            {
                "id": "5826037f-3d20-4079-a3dd-325af038d5b0",
                "startMonth": 7,
                "finalMonth": 12,
                "aliquot": 20.00
            },
            {
                "id": "a5211744-1138-4ccb-8e84-1503c4e0a331",
                "startMonth": 13,
                "finalMonth": 24,
                "aliquot": 17.50
            },
            {
                "id": "acb0b4e1-159b-43c0-8e45-49fc2c14f95e",
                "startMonth": 25,
                "finalMonth": 999,
                "aliquot": 15.00
            }
        ]
    }
]
```

GET /goal/list

```JSON
[
    {
        "id": "a8364a39-c2bb-4db9-af4f-91672da60a22",
        "name": "betinmeta",
        "monthlyDeposit": 10.10,
        "depositTotal": 10.10,
        "balance": 10.00,
        "tax": null,
        "profit": null,
        "goal": 1000.00,
        "duration": 10,
        "startDate": "2019-10-21T00:00:00.000+0000",
        "lastUpdateDate": "2019-10-21T00:00:00.000+0000",
        "investmentType": {
            "id": "765916a3-66ab-4f49-b022-68a56977c410",
            "name": "Nubank",
            "interestRate": 5.40,
            "minInvestmentMonthTime": 0,
            "interest": [
                {
                    "id": "7da11dc2-c94c-453c-87c0-4b233c1a36f9",
                    "startMonth": 0,
                    "finalMonth": 6,
                    "aliquot": 22.50
                },
                {
                    "id": "5826037f-3d20-4079-a3dd-325af038d5b0",
                    "startMonth": 7,
                    "finalMonth": 12,
                    "aliquot": 20.00
                },
                {
                    "id": "a5211744-1138-4ccb-8e84-1503c4e0a331",
                    "startMonth": 13,
                    "finalMonth": 24,
                    "aliquot": 17.50
                },
                {
                    "id": "acb0b4e1-159b-43c0-8e45-49fc2c14f95e",
                    "startMonth": 25,
                    "finalMonth": 999,
                    "aliquot": 15.00
                }
            ]
        },
        "status": null
    }
]
```

POST /goal

```JSON
{
    "name": "betinmeta",
    "monthlyDeposit": 10.10,
    "depositTotal": 10.10,
    "balance": 10.00,
    "goal": 1000.00,
    "duration": 10,
    "investmentType": {
    	"id": "765916a3-66ab-4f49-b022-68a56977c410"
    },
    "startDate": "2019-10-21"
}
```