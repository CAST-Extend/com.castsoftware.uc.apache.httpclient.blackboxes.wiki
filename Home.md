Welcome to the com.castsoftware.uc.apache.httpclient.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional input methods not covered by the standard configuration. This extension provides a partial coverage for various methods of the Apache Components Client library.   
It has been integrated in AIP Core since AIP 8.3.26 (30 july 2020), so users of AIP 8.3.26 or above don't need to download and manage this extension.     

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application to analyses uses Apache Components Http Client to perform HTTP calls (and get response, to be considered as tainted input), and you want to enable User input check Data flow analyzer with accurate results for the dataflow-computed quality rules.

How can one notice such a configuration is required ?     
In case of Maven project files, the following dependency is found in pom.xml:    
```xml
<dependency>    
  <groupId>org.apache.httpcomponents</groupId>    
  <artifactId>httpclient</artifactId>    
  <version>4.5.8</version>    
</dependency>
``` 

Inside the Java source code, the following import are made:    
```java
import org.apache.http.HttpEntity;
import org.apache.http.HttpResponse;
import org.apache.http.client.ResponseHandler;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.entity.StringEntity;
import org.apache.http.impl.client.BasicResponseHandler;
import org.apache.http.impl.client.DefaultHttpClient;

or
import org.apache.http.client.fluent.Request;    // fluent API
or
...
``` 


**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:----------------------- |
| Apache Http client           | org.apache.http.impl.client.DefaultHttpClient | 8.3.26 |     
| Apache Http client fluent API| org.apache.http.client.fluent.Request         | 8.3.26 |   

Since 8.3.26, the above classes' input methods have been defined in AIP (in on-the-fly rules). See AIPCORE-2346

**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |
| Apache Commmons Http Client (end of life) | org.apache.commons.httpclient.HttpClient | not yet defined  |         
   
and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`XXXXXXXXXXXXXX_2.1.0`** (version will vary) has been loaded correctly as follow:              


TOBE copied from first log....



<a name="expect"></a>
# What results can you expect?

Flaw search for Dataflow quality rules will be improved, thanks to new tainted input definitions.

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements
* Main limitation is related to the partical coverage.    
** for instance, the legacy (and deprecated) library **Apache Commons HttpClient** is not covered as of now.    

## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
* Defines 12 input methods for 2 classes, org.apache.http.impl.client.DefaultHttpClient and org.apache.http.client.fluent.Request.

## Version 2.1.1 Release Notes
* Fixed iconURL for display in Extension Downloader





