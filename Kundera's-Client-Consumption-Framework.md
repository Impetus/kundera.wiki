# Introduction

Purpose of Kundera's Client Consumption Framework is to enable Kundera powered applications to provide new ways for other clients to interact with it. A common use case is a reporting solution on NoSQL datastore that is not part of core-application but is hosted elsewhere. This framework provides a layer that other client applications can interact to. Those client applications can leverage Kundera's power and simplicity, not to forget business logic that's already been written as part of core application.

# Kundera-REST Interface

Currently Kundera support REST based interface (Kundera-REST) for what we'll call as "Client consumer applications". Why we choose REST? Umm...because REST has emerged over the past few years as a predominant Web service design model. REST has increasingly displaced other design models such as SOAP and WSDL due to its simpler style. Simplicity runs in parallel with Kundera, ain't it?

Before we explain further, see image below to understand how it works:

![Kundera's Client Consumption Framework](https://docs.google.com/uc?id=0Bw5c4oycbYfdQ3ZTU0hGRFBPN28)


