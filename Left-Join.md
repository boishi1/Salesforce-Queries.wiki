SELECT 
    Account.Name,
    Account.Industry,
    Opportunity.Name,
    Opportunity.StageName,
    Opportunity.CloseDate,
    Opportunity.Amount
FROM 
    Account
LEFT OUTER JOIN 
    Opportunity
ON 
    Account.Id = Opportunity.AccountId
