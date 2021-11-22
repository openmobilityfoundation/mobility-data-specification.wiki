Answering some common technical questions about MDS, data, and implementation.

## How can I get access to MDS data?

The Open Mobility Foundation (OMF) does not have any direct or indirect access to Mobility Data Specification (MDS) data from providers or agencies, unless the endpoints are public (for example, in the Policy, Geography, or Jurisdiction APIs).  You may choose to contact providers or agencies directly if you need access to MDS data for research or other purposes, or see if they have [published any data publicly](https://github.com/openmobilityfoundation/privacy-committee/blob/main/products/state-of-the-practice.md#open-data).

## How do I get a Provider ID ?

A Provider ID is required for using MDS as a provider sharing data with agencies. Find out how to get one in our [Adding a Provider ID](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Adding-an-MDS-Provider-ID) help document.

## How do I get an Agency ID?

An Agency ID is required for using [Policy Requirements](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/policy/README.md#public-hosting). Find out how to get one in our [Adding an Agency ID](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Adding-an-MDS-Agency-ID) help document.

## What format should a UUID be?

UUIDs are used across MDS to identify providers, agencies, vehicles, geographies, policies, and more. They are officially [defined within MDS here](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/general-information.md#uuids).

Your UUIDs should follow the UUID format, eg, 123e4567-e89b-12d3-a456-426614174000. Note the mix of numbers, letters A to F, and dashes.  See this [Wikipedia link](https://en.wikipedia.org/wiki/Universally_unique_identifier#Format) for general details.

For vehicle UUIDs, you need to generate a UUID for each vehicle, and likely store it in your internal database for consistency. You can generate these at random using UUID version 4, or with your server/computer date/time plus mac address using UUID version 1. 

In Python, you should be able to do this natively with the [uuid.uuid4() function](https://docs.python.org/3/library/uuid.html#uuid.uuid4)