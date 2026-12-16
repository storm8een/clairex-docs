# Your First API

This is a walkthrough to your first Ichika API and what `bun create ichika my-app` generates. Four files, one working resource.

## 1- Scaffolding an Ichika Project (Recommended):

Using the `bun create ichika my-app` command, you will get a scaffolded project, ready to go.

The suggested folder structure is to have:

- The `index.ts` file instantiates an Ichika class.

```ts
import { Ichika } from "ichika";
import { puppetKey } from "./keys/puppet.key.ts";

new Ichika(3000).unlock(new puppetKey()).listen();
```

Now we have a running server on port 3000.

**Note:** Ichika constructor accepts no arguments and default port is port 3000.

- The one file that has it all, is called IchikaKey instance.

```ts
import { IchikaKey, IchikaContext } from "ichika";

export class puppetKey extends IchikaKey {
  constructor() {
    // The endpoint
    super("/puppets");
  }

  protected register(): void {
    // The route, controller and http method
    this.routes("get", "/", this.getPuppets);
  }

    // Defining the controller
  private getPuppets(c: ClaireContext): Response {
    return c.response.json({msg: "Hello Ichika!"});
  }
}
```