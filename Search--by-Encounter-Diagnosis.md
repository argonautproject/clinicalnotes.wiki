## Search by Diagnoses

Search using recursive chaining using Encounter.reason or Encounter.diagnosis.condition

- [Approach 1: filter by Encounter.reason codes](#approach-1--filter-by-encounterreason-codes)
- [Approach 2: filter by  Encounter.diagnosis condition codes](#approach-2---filter-by--encounterdiagnosis-condition-codes)

### Approach 1 -filter by Encounter.reason codes

1. Assume filter by Diagnosis using 'DocRef.context.encounter' 
   - Note a lot of this is used instead of Encounter:
~~~
     "context": {
        "related": [
            {
                "ref": {
                    "reference": "EpisodeOfCare/1667380"
                }
~~~
2. Diagnosis code are represented by `Encounter.reason` codes

    e.g., `[Base]/Encounter?reason=194818000`

1. pseudo code:

~~~
Find 

  [Base]/DocumentReference?patient=1316024

    where 

        [Base]/DocumentReference?encounter id in the Filter List
~~~

#### Chained search parameter


- search by patient : `GET [Base]/DocumentReference?patient=[id]`
- add reason code filter : GET '[Base]/Encounter?reason=[reason code]'
- to give you : **'GET [Base]/DocumentReference?patient=[id]&encounter.reason=[reason code]'**


#### Testing on Postman for `https://vonk.furore.com`

- using the Build example:
    - patient resource id 'xcda'
    - encounter resource id 'xcda'
    - encounter reason code "T-D8200"  (arm)

- the Query:

`GET https://vonk.furore.com/DocumentReference?patient=xcda&encounter.reason=T-D8200`

results in a Bundle with a single result.
~~~
{
    "resourceType": "Bundle",
    "id": "f1096425-835f-4a68-9c0c-93c1be91250b",
    "meta": {
        "versionId": "8b96a3a5-6fdc-45ee-afe4-de3673ceb734",
        "lastUpdated": "2018-04-23T16:29:29.085+00:00"
    },
    "type": "searchset",
    "total": 1,
    "link": [
        {
            "relation": "self",
            "url": "https://vonk.furore.com/DocumentReference?encounter.reason=T-D8200"
        }
    ],
    "entry": [
        {
            "fullUrl": "OperationOutcome/aae5b16c-0719-4812-80ce-2f297f981913/_history/5b3ce2f3-f67b-46a0-a367-be57cbf97fa1",
            "resource": {
                "resourceType": "OperationOutcome",
                "id": "aae5b16c-0719-4812-80ce-2f297f981913",
                "meta": {
                    "versionId": "5b3ce2f3-f67b-46a0-a367-be57cbf97fa1",
                    "lastUpdated": "2018-04-23T16:29:29.07+00:00"
                },
                "issue": [
                    {
                        "severity": "error",
                        "code": "exception",
                        "details": {
                            "coding": [
                                {
                                    "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                                    "code": "5006"
                                }
                            ],
                            "text": "Parameter patient could target one of the resourcetypes 'Group, Patient'. Please specify one of those types using the :type modifier."
                        },
                        "location": [
                            "patient=xcda"
                        ]
                    }
                ]
            },
            "search": {
                "mode": "outcome"
            }
        },
        {
            "fullUrl": "https://vonk.furore.com/DocumentReference/example",
            "resource": {
                "resourceType": "DocumentReference",
                "id": "example",
                "meta": {
                    "versionId": "ab08f773-f11c-4052-9afb-a7998279c5b4",
                    "lastUpdated": "2018-03-28T12:56:54.158+00:00"
                },
                "text": {
                    "status": "generated",
                    "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p><b>Generated Narrative with Details</b></p><p><b>id</b>: example</p><p><b>contained</b>: </p><p><b>masterIdentifier</b>: urn:oid:1.3.6.1.4.1.21367.2005.3.7</p><p><b>identifier</b>: urn:oid:1.3.6.1.4.1.21367.2005.3.7.1234</p><p><b>status</b>: current</p><p><b>docStatus</b>: preliminary</p><p><b>type</b>: Outpatient Note <span>(Details : {LOINC code '34108-1' = 'Outpatient Note', given as 'Outpatient Note'})</span></p><p><b>class</b>: History and Physical <span>(Details : {http://ihe.net/xds/connectathon/classCodes code 'History and Physical' = 'History and Physical', given as 'History and Physical'})</span></p><p><b>subject</b>: <a>Patient/xcda</a></p><p><b>created</b>: 24/12/2005 9:35:00 AM</p><p><b>indexed</b>: 24/12/2005 9:43:41 AM</p><p><b>author</b>: <a>Practitioner/xcda1</a>, id: a2; Gerald Smitty </p><p><b>authenticator</b>: <a>Organization/f001</a></p><p><b>custodian</b>: <a>Organization/f001</a></p><h3>RelatesTos</h3><table><tr><td>-</td><td><b>Code</b></td><td><b>Target</b></td></tr><tr><td>*</td><td>appends</td><td><a>DocumentReference/example</a></td></tr></table><p><b>description</b>: Physical</p><p><b>securityLabel</b>: very restricted <span>(Details : {http://hl7.org/fhir/v3/Confidentiality code 'V' = 'very restricted', given as 'very restricted'})</span></p><h3>Contents</h3><table><tr><td>-</td><td><b>Attachment</b></td><td><b>Format</b></td></tr><tr><td>*</td><td/><td>History and Physical Specification (Details: urn:oid:1.3.6.1.4.1.19376.1.2.3 code urn:ihe:pcc:handp:2008 = 'urn:ihe:pcc:handp:2008', stated as 'History and Physical Specification')</td></tr></table><blockquote><p><b>context</b></p><p><b>encounter</b>: <a>Encounter/xcda</a></p><p><b>event</b>: Arm <span>(Details : {http://ihe.net/xds/connectathon/eventCodes code 'T-D8200' = 'T-D8200', given as 'Arm'})</span></p><p><b>period</b>: 23/12/2004 8:00:00 AM --&gt; 23/12/2004 8:01:00 AM</p><p><b>facilityType</b>: Outpatient <span>(Details : {http://www.ihe.net/xds/connectathon/healthcareFacilityTypeCodes code 'Outpatient' = 'Outpatient', given as 'Outpatient'})</span></p><p><b>practiceSetting</b>: General Medicine <span>(Details : {http://www.ihe.net/xds/connectathon/practiceSettingCodes code 'General Medicine' = 'General Medicine', given as 'General Medicine'})</span></p><p><b>sourcePatientInfo</b>: <a>Patient/xcda</a></p><h3>Relateds</h3><table><tr><td>-</td><td><b>Identifier</b></td><td><b>Ref</b></td></tr><tr><td>*</td><td>urn:oid:1.3.6.1.4.1.21367.2005.3.7.2345</td><td><a>Patient/xcda</a></td></tr></table></blockquote></div>"
                },
                "contained": [
                    {
                        "resourceType": "Practitioner",
                        "id": "a2",
                        "name": [
                            {
                                "family": "Smitty",
                                "given": [
                                    "Gerald"
                                ]
                            }
                        ]
                    }
                ],
                "masterIdentifier": {
                    "system": "urn:ietf:rfc:3986",
                    "value": "urn:oid:1.3.6.1.4.1.21367.2005.3.7"
                },
                "identifier": [
                    {
                        "system": "urn:ietf:rfc:3986",
                        "value": "urn:oid:1.3.6.1.4.1.21367.2005.3.7.1234"
                    }
                ],
                "status": "current",
                "docStatus": "preliminary",
                "type": {
                    "coding": [
                        {
                            "system": "http://loinc.org",
                            "code": "34108-1",
                            "display": "Outpatient Note"
                        }
                    ]
                },
                "class": {
                    "coding": [
                        {
                            "system": "http://ihe.net/xds/connectathon/classCodes",
                            "code": "History and Physical",
                            "display": "History and Physical"
                        }
                    ]
                },
                "subject": {
                    "reference": "https://vonk.furore.com/Patient/xcda"
                },
                "created": "2005-12-24T09:35:00+11:00",
                "indexed": "2005-12-24T09:43:41+11:00",
                "author": [
                    {
                        "reference": "https://vonk.furore.com/Practitioner/xcda1"
                    },
                    {
                        "reference": "#a2"
                    }
                ],
                "authenticator": {
                    "reference": "https://vonk.furore.com/Organization/f001"
                },
                "custodian": {
                    "reference": "https://vonk.furore.com/Organization/f001"
                },
                "relatesTo": [
                    {
                        "code": "appends",
                        "target": {
                            "reference": "https://vonk.furore.com/DocumentReference/example"
                        }
                    }
                ],
                "description": "Physical",
                "securityLabel": [
                    {
                        "coding": [
                            {
                                "system": "http://hl7.org/fhir/v3/Confidentiality",
                                "code": "V",
                                "display": "very restricted"
                            }
                        ]
                    }
                ],
                "content": [
                    {
                        "attachment": {
                            "contentType": "application/hl7-v3+xml",
                            "language": "en-US",
                            "url": "http://example.org/xds/mhd/Binary/07a6483f-732b-461e-86b6-edb665c45510",
                            "size": 3654,
                            "hash": "2jmj7l5rSw0yVb/vlWAYkK/YBwk="
                        },
                        "format": {
                            "system": "urn:oid:1.3.6.1.4.1.19376.1.2.3",
                            "code": "urn:ihe:pcc:handp:2008",
                            "display": "History and Physical Specification"
                        }
                    }
                ],
                "context": {
                    "encounter": {
                        "reference": "https://vonk.furore.com/Encounter/xcda"
                    },
                    "event": [
                        {
                            "coding": [
                                {
                                    "system": "http://ihe.net/xds/connectathon/eventCodes",
                                    "code": "T-D8200",
                                    "display": "Arm"
                                }
                            ]
                        }
                    ],
                    "period": {
                        "start": "2004-12-23T08:00:00+11:00",
                        "end": "2004-12-23T08:01:00+11:00"
                    },
                    "facilityType": {
                        "coding": [
                            {
                                "system": "http://www.ihe.net/xds/connectathon/healthcareFacilityTypeCodes",
                                "code": "Outpatient",
                                "display": "Outpatient"
                            }
                        ]
                    },
                    "practiceSetting": {
                        "coding": [
                            {
                                "system": "http://www.ihe.net/xds/connectathon/practiceSettingCodes",
                                "code": "General Medicine",
                                "display": "General Medicine"
                            }
                        ]
                    },
                    "sourcePatientInfo": {
                        "reference": "https://vonk.furore.com/Patient/xcda"
                    },
                    "related": [
                        {
                            "identifier": {
                                "system": "urn:ietf:rfc:3986",
                                "value": "urn:oid:1.3.6.1.4.1.21367.2005.3.7.2345"
                            },
                            "ref": {
                                "reference": "https://vonk.furore.com/Patient/xcda"
                            }
                        }
                    ]
                }
            },
            "search": {
                "mode": "match"
            }
        }
    ]
}
~~~





### Approach 2  -filter by  Encounter.diagnosis condition codes
1. Assume filter by Diagnosis using 'DocRef.context.encounter' 
Note a lot of this is used instead of Encounter
"context": {
    "related": [
        {
            "ref": {
                "reference": "EpisodeOfCare/1667380"
            }
~~~
2. Search for Encounter.diagnosis to get to Condition

    [Base]/Encounter?diagnosis=Condition/[id]
    
1. Encounter Diagnosis is represented in Condition resource as 'Condition.code'

    [Base]/Condition?code=194818000

1. Filter by Condition code to get Conditions to filter Encounters


1. pseudo code:

~~~
Find 

  [Base]/DocumentReference?patient=1316024

    where 

        [Base]/DocumentReference?encounter id in the Filter List
~~~

#### Chained search parameter


- search by patient : `GET [Base]/DocumentReference?patient=[id]`
- add Encounter filter : GET '[Base]/Encounter?diagnosis=Condition/[id]'
- add Condition filter : GET '[Base]/Condition?code=194818000'
- to give you : **'GET [Base]/DocumentReference?patient=[id]&encounter.diagnosis:Condition.code=[reason code]'**

#### Testing on Postman for `https://vonk.furore.com`

- using the Build example:
    - patient resource id 'xcda'
    - encounter resource id 'xcda'
    - condition reouurce id 'xcda'
    - condition  code "foo"  (foo)

- the Query:

**GET** 'http://vonk.furore.com/DocumentReference?patient=xcda&encounter.diagnosis:Condition.code=foo'

results in a Bundle with a single result.

~~~
{
    "resourceType": "Bundle",
    "id": "c6a4c173-796f-4296-ba77-b063c9ffcc02",
    "meta": {
        "versionId": "1ac32a6d-a570-48a5-a326-da8eba68f487",
        "lastUpdated": "2018-04-23T18:03:45.716+00:00"
    },
    "type": "searchset",
    "total": 1,
    "link": [
        {
            "relation": "self",
            "url": "http://vonk.furore.com/DocumentReference?patient:Patient=xcda&encounter.diagnosis:Condition.code=foo"
        }
    ],
    "entry": [
        {
            "fullUrl": "http://vonk.furore.com/DocumentReference/example",
            "resource": {
                "resourceType": "DocumentReference",
                "id": "example",
                "meta": {
                    "versionId": "ab08f773-f11c-4052-9afb-a7998279c5b4",
                    "lastUpdated": "2018-03-28T12:56:54.158+00:00"
                },
                "text": {
                    "status": "generated",
                    "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p><b>Generated Narrative with Details</b></p><p><b>id</b>: example</p><p><b>contained</b>: </p><p><b>masterIdentifier</b>: urn:oid:1.3.6.1.4.1.21367.2005.3.7</p><p><b>identifier</b>: urn:oid:1.3.6.1.4.1.21367.2005.3.7.1234</p><p><b>status</b>: current</p><p><b>docStatus</b>: preliminary</p><p><b>type</b>: Outpatient Note <span>(Details : {LOINC code '34108-1' = 'Outpatient Note', given as 'Outpatient Note'})</span></p><p><b>class</b>: History and Physical <span>(Details : {http://ihe.net/xds/connectathon/classCodes code 'History and Physical' = 'History and Physical', given as 'History and Physical'})</span></p><p><b>subject</b>: <a>Patient/xcda</a></p><p><b>created</b>: 24/12/2005 9:35:00 AM</p><p><b>indexed</b>: 24/12/2005 9:43:41 AM</p><p><b>author</b>: <a>Practitioner/xcda1</a>, id: a2; Gerald Smitty </p><p><b>authenticator</b>: <a>Organization/f001</a></p><p><b>custodian</b>: <a>Organization/f001</a></p><h3>RelatesTos</h3><table><tr><td>-</td><td><b>Code</b></td><td><b>Target</b></td></tr><tr><td>*</td><td>appends</td><td><a>DocumentReference/example</a></td></tr></table><p><b>description</b>: Physical</p><p><b>securityLabel</b>: very restricted <span>(Details : {http://hl7.org/fhir/v3/Confidentiality code 'V' = 'very restricted', given as 'very restricted'})</span></p><h3>Contents</h3><table><tr><td>-</td><td><b>Attachment</b></td><td><b>Format</b></td></tr><tr><td>*</td><td/><td>History and Physical Specification (Details: urn:oid:1.3.6.1.4.1.19376.1.2.3 code urn:ihe:pcc:handp:2008 = 'urn:ihe:pcc:handp:2008', stated as 'History and Physical Specification')</td></tr></table><blockquote><p><b>context</b></p><p><b>encounter</b>: <a>Encounter/xcda</a></p><p><b>event</b>: Arm <span>(Details : {http://ihe.net/xds/connectathon/eventCodes code 'T-D8200' = 'T-D8200', given as 'Arm'})</span></p><p><b>period</b>: 23/12/2004 8:00:00 AM --&gt; 23/12/2004 8:01:00 AM</p><p><b>facilityType</b>: Outpatient <span>(Details : {http://www.ihe.net/xds/connectathon/healthcareFacilityTypeCodes code 'Outpatient' = 'Outpatient', given as 'Outpatient'})</span></p><p><b>practiceSetting</b>: General Medicine <span>(Details : {http://www.ihe.net/xds/connectathon/practiceSettingCodes code 'General Medicine' = 'General Medicine', given as 'General Medicine'})</span></p><p><b>sourcePatientInfo</b>: <a>Patient/xcda</a></p><h3>Relateds</h3><table><tr><td>-</td><td><b>Identifier</b></td><td><b>Ref</b></td></tr><tr><td>*</td><td>urn:oid:1.3.6.1.4.1.21367.2005.3.7.2345</td><td><a>Patient/xcda</a></td></tr></table></blockquote></div>"
                },
                "contained": [
                    {
                        "resourceType": "Practitioner",
                        "id": "a2",
                        "name": [
                            {
                                "family": "Smitty",
                                "given": [
                                    "Gerald"
                                ]
                            }
                        ]
                    }
                ],
                "masterIdentifier": {
                    "system": "urn:ietf:rfc:3986",
                    "value": "urn:oid:1.3.6.1.4.1.21367.2005.3.7"
                },
                "identifier": [
                    {
                        "system": "urn:ietf:rfc:3986",
                        "value": "urn:oid:1.3.6.1.4.1.21367.2005.3.7.1234"
                    }
                ],
                "status": "current",
                "docStatus": "preliminary",
                "type": {
                    "coding": [
                        {
                            "system": "http://loinc.org",
                            "code": "34108-1",
                            "display": "Outpatient Note"
                        }
                    ]
                },
                "class": {
                    "coding": [
                        {
                            "system": "http://ihe.net/xds/connectathon/classCodes",
                            "code": "History and Physical",
                            "display": "History and Physical"
                        }
                    ]
                },
                "subject": {
                    "reference": "http://vonk.furore.com/Patient/xcda"
                },
                "created": "2005-12-24T09:35:00+11:00",
                "indexed": "2005-12-24T09:43:41+11:00",
                "author": [
                    {
                        "reference": "http://vonk.furore.com/Practitioner/xcda1"
                    },
                    {
                        "reference": "#a2"
                    }
                ],
                "authenticator": {
                    "reference": "http://vonk.furore.com/Organization/f001"
                },
                "custodian": {
                    "reference": "http://vonk.furore.com/Organization/f001"
                },
                "relatesTo": [
                    {
                        "code": "appends",
                        "target": {
                            "reference": "http://vonk.furore.com/DocumentReference/example"
                        }
                    }
                ],
                "description": "Physical",
                "securityLabel": [
                    {
                        "coding": [
                            {
                                "system": "http://hl7.org/fhir/v3/Confidentiality",
                                "code": "V",
                                "display": "very restricted"
                            }
                        ]
                    }
                ],
                "content": [
                    {
                        "attachment": {
                            "contentType": "application/hl7-v3+xml",
                            "language": "en-US",
                            "url": "http://example.org/xds/mhd/Binary/07a6483f-732b-461e-86b6-edb665c45510",
                            "size": 3654,
                            "hash": "2jmj7l5rSw0yVb/vlWAYkK/YBwk="
                        },
                        "format": {
                            "system": "urn:oid:1.3.6.1.4.1.19376.1.2.3",
                            "code": "urn:ihe:pcc:handp:2008",
                            "display": "History and Physical Specification"
                        }
                    }
                ],
                "context": {
                    "encounter": {
                        "reference": "http://vonk.furore.com/Encounter/xcda"
                    },
                    "event": [
                        {
                            "coding": [
                                {
                                    "system": "http://ihe.net/xds/connectathon/eventCodes",
                                    "code": "T-D8200",
                                    "display": "Arm"
                                }
                            ]
                        }
                    ],
                    "period": {
                        "start": "2004-12-23T08:00:00+11:00",
                        "end": "2004-12-23T08:01:00+11:00"
                    },
                    "facilityType": {
                        "coding": [
                            {
                                "system": "http://www.ihe.net/xds/connectathon/healthcareFacilityTypeCodes",
                                "code": "Outpatient",
                                "display": "Outpatient"
                            }
                        ]
                    },
                    "practiceSetting": {
                        "coding": [
                            {
                                "system": "http://www.ihe.net/xds/connectathon/practiceSettingCodes",
                                "code": "General Medicine",
                                "display": "General Medicine"
                            }
                        ]
                    },
                    "sourcePatientInfo": {
                        "reference": "http://vonk.furore.com/Patient/xcda"
                    },
                    "related": [
                        {
                            "identifier": {
                                "system": "urn:ietf:rfc:3986",
                                "value": "urn:oid:1.3.6.1.4.1.21367.2005.3.7.2345"
                            },
                            "ref": {
                                "reference": "http://vonk.furore.com/Patient/xcda"
                            }
                        }
                    ]
                }
            },
            "search": {
                "mode": "match"
            }
        }
    ]
}
~~~



