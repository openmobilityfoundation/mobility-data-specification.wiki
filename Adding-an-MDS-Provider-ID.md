# How Do I Get a MDS Provider ID?

MDS uses Provider IDs through the spec to designate specific providers in a unique, consistent, and comprehensive way.

If you are a new mobility service provider or a data solution provider and need an MDS ID you must add a unique `provider_id` to our [providers.csv](https://github.com/openmobilityfoundation/mobility-data-specification/blob/dev/providers.csv) file.

You can do this by opening a [Pull Request](#pull-request) or an [Issue](#issue) here on GitHub.

## Pull Request

If you are comfortable with GitHub, you fork the `dev` branch to your GitHub account, make your update there by adding a new row of information needed for your company, in CSV format with these fields:

`provider_name,mode_id,provider_id,url,mds_api_url,gbfs_api_url`

Then [create a pull request](https://github.com/openmobilityfoundation/mobility-data-specification/pulls) from your account's repository back to the OMF MDS `dev` branch.

**Examples**:

`Bird,micromobility,2411d395-04f2-47c9-ab66-d09e9e3c3251,https://www.bird.co,https://mds.bird.co,https://mds.bird.co/gbfs`
 
`Spin,micromobility,70aa475d-1fcd-4504-b69c-2eeb2107f7be,https://www.spin.app,https://web.spin.pm/api/mds/v1,`

**Fields:**

- `provider_name` - Short name of your company with proper capitalization.

- `mode_id` - The mode that this provider supports. Use the [mode short identifier](https://github.com/openmobilityfoundation/mobility-data-specification/blob/feature-modes-cleanup/modes/README.md#list-of-supported-modes) (e.g. `micromobility`). Register a unique ID for each mode you support.

- `provider_id` - A random [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) version 4. There are lots of ways to generate a unique UUID, like using [this website](https://www.uuidgenerator.net/version4).

- `url` - URL to the home page of your company.

- `mds_api_url` - Full https:// URL where your root MDS feeds are located.

- `gbfs_api_url` - Full https:// URL where your public [GBFS](#GBFS) feeds are located.

**Important**

If it's your first time contributing, you must sign the [Contributor License Agreement](https://www.openmobilityfoundation.org/how-to-contribute/) if you are doing a Pull Request. Click the ![CLA assistant check](https://cla-assistant.io/pull/badge/not_signed) button on your Pull Request page and follow the instructions. We cannot merge your changes until this is complete.

Once it looks good on our end, we will merge it to the `dev` branch so it's live and you can start referring to and using it. This may take a few days.

## Issue

Alternatively and possibly easier, you can open an [Issue here](https://github.com/openmobilityfoundation/mobility-data-specification/issues) and describe what you'd like to have added, and then the OMF Staff can create a pull request and update it for you.

Once it looks good on your end, we will merge it to the `dev` branch so it's live and you can start referring to and using it. 

It may take a few days for us to create a branch and setup a pull request. If you would like to expedite the process, please create a pull request instead of an issue.

## Using Your ID

You can start start referring to and using your ID as soon as it's live in the `dev` branch. In the next MDS release, the OMF will push it to the `main` (default) branch as well.

When complete, we will also add you to our OMF website "MDS Users" page list of [Mobility Providers Using MDS](https://www.openmobilityfoundation.org/mds-users/#mobility-providers-using-mds).

## GBFS

Once you are up and running with your private MDS feeds for agencies, note that there is a requirement to have public GBFS feeds as well to be MDS compliant.

Please come back and add your GBFS URL to the end of your `providers.csv` listing when it's live.

Note that [GBFS has a similar file](https://github.com/NABSA/gbfs#systems-catalog---systems-implementing-gbfs) called [systems.csv](https://github.com/NABSA/gbfs/blob/master/systems.csv), and you should add yourself there too when you get your feeds up and running.

# Help

If you need help, please [contact](https://www.openmobilityfoundation.org/get-in-touch/) the OMF Staff.
