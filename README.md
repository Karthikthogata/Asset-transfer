public without sharing class AssetTransfersController {
    @AuraEnabled
	public static List<Account> getAccounts() {
        return [SELECT Id, Name FROM Account];
    }

    @AuraEnabled
	public static List<Contact> getContacts() {
        return [SELECT Id, Name, AccountId FROM Contact WHERE AccountId != null];
    }

    @AuraEnabled
	public static String save(Asset_Transfers__c transfer) {
        try {
            insert transfer;
            return transfer.Id;
        } catch(Exception e) {
            return 'Error';
        }
    }

	@AuraEnabled
	public static List<FieldInfo> getDealerPortalFieldSetFields(String fieldSetName) {
        String objectName = 'Asset_Transfers__c';

        Schema.SObjectType sobjectType = Schema.getGlobalDescribe().get(objectName);
        if (sobjectType == null) {
            throw new AuraHandledException('Object not found: ' + objectName);
        }

        Schema.DescribeSObjectResult describeResult = sobjectType.getDescribe();
        Schema.FieldSet fieldSet = describeResult.fieldSets.getMap().get(fieldSetName);
        if (fieldSet == null) {
            throw new AuraHandledException('FieldSet not found: ' + fieldSetName);
        }

        List<FieldInfo> fields = new List<FieldInfo>();
        for (Schema.FieldSetMember f : fieldSet.getFields()) {
			fields.add(new FieldInfo(f.getLabel(), f.getFieldPath(), String.valueOf(f.getType())));
        }
        return fields;
    }

	@AuraEnabled
	public static List<Asset_Transfers__c> getAssetTransferRecords(List<String> fields) {
		String objectName = 'Asset_Transfers__c';

        // Get AccountId from current User's Details
		User user = [SELECT Id, AccountId FROM User WHERE Id = :UserInfo.getUserId()];

		if (user?.AccountId != null) {
            // Build dynamic SOQL query
            String soql = 'SELECT ' + String.join(fields, ', ') + ' FROM ' + objectName 
                + ' WHERE Recieving_Dealership__c = \'' + user.AccountId + '\' OR Transferring_Dealership__c = \'' + user.AccountId + '\'';
            List<Asset_Transfers__c> assetTransfers = Database.query(soql);
            return assetTransfers;
        }
        return null;
    }

	public class FieldInfo {
        @AuraEnabled public String label { get; set; }
        @AuraEnabled public String fieldName { get; set; }
        @AuraEnabled public String type { get; set; }

        public FieldInfo(String label, String fieldName, String type) {
            this.label = label;
            this.fieldName = fieldName;
            this.type = type;
        }
    }
}
