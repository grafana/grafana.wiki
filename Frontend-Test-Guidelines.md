## General

* A test for component `dir/a.ts` resides in `dir/specs/a.(jest|spec).ts`. 
* A test for React component `dir/a.tsx` resides in `dir/a.jest.tsx`
* Tests are unit tests and should not instantiate the whole app.
* Learn from other, recently written tests.
* Tests are written in Jest. **Note**: Old Karma tests are being migrated to Jest. If you need to modify old tests it's fine to do this for existing functions. If you add a new function or component, please set a up a new `.jest.ts` test file.

## Guidelines

* Pure functions are easier to test than object members. Try writing the code accordingly.
* When instantiating classes try to provide the absolute minimum in the constructor.
* Keep the tests as framework-agnostic as possible, e.g.,:
  * remove angular-specific mocks
  * replace `ctx.$q.when()` with `Promise.resolve()`. Use the `q` package to handle cases where `.finally()` is a problem: `q.when()`.

## Structure

* Execute the function that's being tested in the test block, not in `setup` or `beforeEach`.
* Make clear what's being tested:

```js
import MyComponent, { processData } from '../MyComponent';

describe('MyComponent', () => {
  // Component-wide tests
  it('should do something', () => {
  });

  // Component-member tests
  describe('modifyComponent()', () => {
    it('should modify the component like this', () => {
      const component = new MyComponent();

      let options = {};
      component.modifyComponent(options);
      expect(component.x).toBe(..);

      options = { foo: 42 };
      component.modifyComponent(options);
      expect(component.x).toBe(..);
    });
  });
});

// Pure functions
describe('processData()', () => {
  it('should transform input to output', () => {
  });
});
```

## Examples

Setups stubs and passes them as parameters into the constructor:
- https://github.com/grafana/grafana/blob/master/public/app/features/dashboard/specs/change_tracker.jest.ts

These tests use the simple backend_srv stub(https://github.com/grafana/grafana/blob/master/public/test/mocks/backend_srv.ts):

- https://github.com/grafana/grafana/blob/master/public/app/containers/ManageDashboards/FolderSettings.jest.tsx#L12
- https://github.com/grafana/grafana/blob/master/public/app/containers/AlertRuleList/AlertRuleList.jest.tsx#L13

This test uses a Jest mock to test if an event has been emitted which can be useful sometimes. Most of the time you should use a stub rather than a mock but this is a case where you have to use a mock:

- https://github.com/grafana/grafana/blob/master/public/app/core/specs/search_results.jest.ts