SELECT 
    Account.Name,
    Account.Industry,
    Opportunity.Name,
    Opportunity.StageName,
    Opportunity.CloseDate,
    Opportunity.Amount
FROM 
    Account
INNER JOIN 
    Opportunity
ON 
    Account.Id = Opportunity.AccountId
