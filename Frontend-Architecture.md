# Frontend Architecture

This document provides a comprehensive technical overview of Identity Director's frontend architecture, built with Angular 14.2 and TypeScript 4.8. It explains how XML configurations are transformed into dynamic, reactive Angular components with full data binding and validation.

## Technology Stack

| Layer | Technology | Version | Purpose |
|-------|------------|---------|----------|
| **Framework** | Angular | 14.2.6 | Core application framework |
| **Language** | TypeScript | 4.8.4 | Type-safe development |
| **State Management** | RxJS | 7.8.1 | Reactive programming and observables |
| **UI Components** | Angular Material | 14.2.5 | Material Design components |
| **Styling** | Bootstrap | 5.2.2 | Responsive grid and utilities |
| **Authentication** | MSAL Angular | 2.5.8 | Azure AD integration |
| **Build Tool** | Angular CLI | 14.2.6 | Development and build pipeline |
| **Package Manager** | npm | 8.x+ | Dependency management |

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                  Identity Director Frontend                  │
├─────────────────────────────────────────────────────────────┤
│                      Angular 14.2.6                         │
├──────────────┬────────────────┬──────────────┬─────────────┤
│   Modules    │    Services    │  Components  │  Directives │
├──────────────┼────────────────┼──────────────┼─────────────┤
│ AppModule    │ CacheService   │ AppComponent │ Validators  │
│ LayoutModule │ DetailService  │ Resource     │ Guards      │
│ ResourceModule│ ResourceService│ Detail       │ Pipes       │
│ SharedModule │ LanguageService│ Wizard       │ Interceptors│
│              │ MsalService    │ ViewTab      │             │
└──────────────┴────────────────┴──────────────┴─────────────┘
```

## Application Bootstrap and Initialization

### Bootstrap Flow

```typescript
// main.ts - Application entry point
platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch(err => console.error(err));

// app.module.ts - Root module configuration
@NgModule({
  imports: [
    BrowserModule,
    BrowserAnimationsModule,
    HttpClientModule,
    MsalModule, // Azure AD authentication
    // ... other modules
  ],
  bootstrap: [AppComponent, MsalRedirectComponent]
})
```

### Environment-Specific Configuration

The application supports multiple deployment modes configured via `MYENV.Type`:

- **On-Premise**: Windows Authentication with Kerberos
- **Cloud**: Azure AD with MSAL authentication
- **Hybrid**: Mixed authentication modes

## Authentication Architecture

### MSAL Integration (Cloud Mode)

```typescript
// MSAL Configuration (app.module.ts:116-158)
export function MSALInstanceFactory(): PublicClientApplication {
  return new PublicClientApplication({
    auth: {
      clientId: environment.msalConfig.clientId,
      authority: 'https://login.microsoftonline.com/' + environment.msalConfig.tenant,
      redirectUri: window.location.origin
    },
    cache: {
      cacheLocation: BrowserCacheLocation.LocalStorage
    }
  });
}

// Protected routes with MsalGuard
const routes: Routes = [
  {
    path: '',
    component: LayoutComponent,
    canActivate: MYENV.Type === "Cloud" ? [MsalGuard] : [],
    children: [...]
  }
];
```

### Authentication Flow

1. User accesses protected route
2. MsalGuard checks authentication status
3. If not authenticated, redirect to Azure AD
4. After successful login, acquire access token
5. Token attached to API requests via MsalInterceptor
6. Backend validates token and returns data

## XML Processing Pipeline

### 1. Configuration Retrieval

```typescript
// DialogConfigurationService fetches ViewConfiguration objects
ViewConfiguration Resource (MIM Service)
    ↓
REST API: GET /api/v2/resources/
    ↓
UIConfiguration Attribute (XML String)
    ↓
DialogConfigurationService.getDialogConfiguration()
    ↓
CacheService (with RxJS shareReplay caching)
```

### 2. XML to JSON Conversion

```typescript
// XmlToJsonConverterService (src/app/cache/xml-to-json-converter.service.ts)
XML String
    ↓
DOMParser.parseFromString(xmlString, 'text/xml')
    ↓
Recursive element processing
    ↓
JSON Object (Newtonsoft.Json compatible format)
```

**Implementation Details:**
```typescript
convert(xmlString: string): any {
  const document = this.parseXmlString(xmlString);
  const result: any = {};
  
  if (document.documentElement) {
    const rootName = document.documentElement.nodeName;
    result[rootName] = this.processElement(document.documentElement);
  }
  
  return result;
}
```

**Conversion Rules:**
- Attributes → `@` prefix: `<my:Control my:Name="test">` → `{ "@my:Name": "test" }`
- Text content → `#text`: `<tag>content</tag>` → `{ "#text": "content" }`
- CDATA → `#cdata-section`: `<![CDATA[data]]>` → `{ "#cdata-section": "data" }`
- Mixed content preserved in order
- Empty elements → `{}`

### 3. Configuration Parsing

```typescript
// DetailService.parseDialogConfig (src/app/resource/detail/detail.service.ts:174)
private parseDialogConfig(dgConf: DialogConfiguration, resourceType: string): ViewConfig {
  const jsonConfig = this.xmlToJson.convert(dgConf.configuration);
  const inputBtc = new ViewConfig();
  
  // Parse panel and groupings
  const panel = confObj['my:ObjectControlConfiguration']['my:Panel'];
  const grouping: any[] = panel['my:Grouping'];
  
  grouping.forEach((group) => {
    if (group['@my:IsSummary'] === "true") {
      inputBtc.HasSummary = true;
      // Parse summary configuration
    } else if (group['@my:IsHeader'] === "true") {
      // Parse header configuration
    } else {
      // Parse tab configuration
      const tc = new DetailTabconfig();
      tc.setName(this.resolveAll(group['@my:Name'], dgConf, resourceType));
      tc.setCaption(this.resolveAll(group['@my:Caption'], dgConf, resourceType));
      tc = this.parseControlsConfig(group, dgConf, resourceType, tc, inputBtc);
      // Add to tabs
    }
  });
  
  return inputBtc;
}
```

**ViewConfig Structure:**
```typescript
ViewConfig
├── DisplayName: Observable<string>
├── ObjectType: string
├── HasSummary: boolean
├── Details: Observable<DetailTabconfig[]>
│   ├── Name: Observable<ValuesObject<string>>
│   ├── Caption: Observable<ValuesObject<string>>
│   ├── Visible: Observable<boolean>
│   ├── Enabled: Observable<boolean>
│   └── Controls: DetailControl[]
│       ├── TypeName: Observable<ValuesObject<string>>
│       ├── Properties: Map<string, Observable<any>>
│       ├── RightsLevel: Observable<string[]>
│       └── Bindings: resolved Observable chains
```

### 4. Component Rendering Pipeline

```typescript
// Component rendering flow with actual file locations
ViewConfig
    ↓
ResourceDetailComponent (src/app/resource/detail/detail.component.ts)
    ↓
ViewTabComponent (src/app/resource/detail/viewtab.component.ts)
    ↓
Dynamic Component Creation via NgSwitch (viewtab.component.html:3)
    ↓
Control Components (src/app/resource/detail/controls/ctrl-*.component.ts)
```

**Template-Driven Rendering (viewtab.component.html):**
```html
<div *ngFor="let ctrl of _controls">
  <div [ngSwitch]="ignoreCatchObservable(ctrl?.TypeName) | async">
    <ctrl-textbox *ngSwitchCase="'UocTextBox'"
                  [config]="ctrl"
                  [editEnabled]="editEnabled"
                  [freshResource]="freshResource"
                  #control></ctrl-textbox>
    <ctrl-datetime *ngSwitchCase="'UocDateTimeControl'"
                   [config]="ctrl"
                   [editEnabled]="editEnabled"
                   #control></ctrl-datetime>
    <!-- ... 30+ control types ... -->
  </div>
</div>
```

## Component Architecture

### Component Hierarchy

```
AppComponent (src/app/app.component.ts)
├── MsalRedirectComponent (for Azure AD callbacks)
└── LayoutComponent (src/app/layout/layout.component.ts)
    ├── HeaderComponent (src/app/layout/header/header.component.ts)
    │   ├── User Menu
    │   ├── Theme Switcher
    │   └── Language Selector
    ├── SidenavComponent (src/app/layout/sidenav/sidenav.component.ts)
    │   ├── NavigationTree
    │   └── QuickLinks
    └── MainContentComponent
        └── RouterOutlet (dynamic routing)
            ├── ResourceComponent (src/app/resource/resource.component.ts)
            │   ├── ResourceDetailComponent
            │   │   └── ViewTabComponent
            │   │       └── [30+ Dynamic Control Components]
            │   ├── ResourceWizardComponent
            │   ├── ResourceTimelineComponent
            │   └── ResourceSearchComponent
            ├── HomeComponent (src/app/home/home.component.ts)
            └── AdminComponents (lazy loaded)
```

### Control Component Architecture

```typescript
// Base Class Hierarchy
AbstractControlReadonlyComponent (src/app/resource/detail/controls/abstract-control-readonly.component.ts)
    ↑ extends
AbstractControlComponent (src/app/resource/detail/controls/abstract-control.component.ts)
    ↑ extends
[Specific Control Component] (e.g., CtrlTextboxComponent)

// Component Lifecycle Implementation
constructor(
  protected changeDetector: ChangeDetectorRef,
  protected detailService: DetailService,
  protected cacheService: CacheService
)
    ↓
ngOnInit() {
  this.initMain(); // Initialize base functionality
  this.initControl(); // Control-specific setup
}
    ↓
initMain() { // From AbstractControlComponent
  // 1. Create FormControl with validators
  this.formControl = new FormControl(null, validators, asyncValidators);
  
  // 2. Setup source Observable chain
  this.source$ = this.resolveBinding(sourceBinding).pipe(
    distinctUntilChanged(),
    shareReplay(1)
  );
  
  // 3. Initialize validators based on properties
  if (this.required) validators.push(Validators.required);
  if (this.pattern) validators.push(Validators.pattern(this.pattern));
  
  // 4. Setup target binding for saves
  this.target$ = this.formControl.valueChanges.pipe(
    debounceTime(300),
    distinctUntilChanged()
  );
}
    ↓
ngAfterViewInit() {
  // Subscribe to source changes
  this.source$.subscribe(value => {
    this.formControl.setValue(value, { emitEvent: false });
    this.changeDetector.markForCheck();
  });
}
    ↓
ngOnDestroy() {
  // Cleanup subscriptions
  this.destroy$.next();
  this.destroy$.complete();
}
```

## Service Layer Architecture

### Core Services

#### CacheService (src/app/cache/cache.service.ts)

Central state management and data caching service:

```typescript
@Injectable({ providedIn: 'root' })
export class CacheService {
  // Cached observables for efficiency
  private resourceCache = new Map<string, Observable<Resource>>();
  private schemaCache: Observable<Schema>;
  private currentUserCache: Observable<User>;
  private navigationCache: Observable<Navigation>;
  
  constructor(
    private http: HttpClient,
    private languageService: LanguageService
  ) {}
  
  // Resource management with caching
  getResource(id: string): Observable<Resource> {
    if (!this.resourceCache.has(id)) {
      this.resourceCache.set(id, 
        this.http.get<Resource>(`/api/v2/resources/${id}`).pipe(
          shareReplay(1),
          catchError(this.handleError)
        )
      );
    }
    return this.resourceCache.get(id)!;
  }
  
  // Schema retrieval with permanent cache
  getSchema(): Observable<Schema> {
    if (!this.schemaCache) {
      this.schemaCache = this.http.get<Schema>('/api/v2/schema').pipe(
        shareReplay(1)
      );
    }
    return this.schemaCache;
  }
  
  // Current user with session cache
  getCurrentUser(): Observable<User> {
    if (!this.currentUserCache) {
      this.currentUserCache = this.http.get<User>('/api/v2/currentuser').pipe(
        shareReplay(1)
      );
    }
    return this.currentUserCache;
  }
  
  // Clear cache on logout or session change
  clearCache(): void {
    this.resourceCache.clear();
    this.currentUserCache = null;
    // Keep schema cache as it rarely changes
  }
}
```

#### DetailService (src/app/resource/detail/detail.service.ts)

Handles dialog configuration parsing, binding resolution, and expression evaluation:

```typescript
@Injectable({ providedIn: 'root' })
export class DetailService {
  constructor(
    private cacheService: CacheService,
    private xmlToJson: XmlToJsonConverterService,
    private expressionParser: ExpressionParserService
  ) {}
  
  // Parse XML configuration into ViewConfig
  parseDialogConfig(
    dgConf: DialogConfiguration, 
    resourceType: string, 
    create: boolean = false
  ): ViewConfig {
    const jsonConfig = this.xmlToJson.convert(dgConf.configuration);
    const viewConfig = new ViewConfig();
    // ... parsing logic
    return viewConfig;
  }
  
  // Resolve data bindings to observables
  resolveBinding(binding: string, context: BindingContext): Observable<any> {
    const { source, path } = this.parseBinding(binding);
    
    switch(source) {
      case 'object':
        return context.resource$.pipe(
          map(res => this.navigatePath(res, path))
        );
      case 'schema':
        return context.schema$.pipe(
          map(schema => this.navigatePath(schema, path))
        );
      case 'rights':
        return context.rights$.pipe(
          map(rights => rights[path])
        );
      case 'user':
        return this.cacheService.getCurrentUser().pipe(
          map(user => this.navigatePath(user, path))
        );
      default:
        return of(null);
    }
  }
  
  // Evaluate expressions with bindings
  resolveExpression(expression: string, context: BindingContext): Observable<boolean> {
    // Extract bindings from expression
    const bindings = this.extractBindings(expression);
    
    // Resolve all bindings
    const resolvedBindings$ = bindings.map(b => 
      this.resolveBinding(b, context).pipe(
        map(value => ({ binding: b, value }))
      )
    );
    
    // Combine and evaluate
    return combineLatest(resolvedBindings$).pipe(
      map(resolved => {
        let expr = expression;
        resolved.forEach(({ binding, value }) => {
          expr = expr.replace(binding, JSON.stringify(value));
        });
        return this.expressionParser.evaluate(expr);
      })
    );
  }
  
  // Resolve environment variables
  resolveEnvironmentVariable(variable: string): string {
    const patterns = {
      '%LoginID%': () => this.cacheService.getCurrentUser().pipe(map(u => u.ObjectID)),
      '%Today%': () => of(new Date().toISOString()),
      '%ObjectID%': () => this.context.resource$.pipe(map(r => r.ObjectID)),
      '%FromToday_(\d+)%': (days) => of(this.addDays(new Date(), parseInt(days)))
    };
    
    // Match and resolve pattern
    for (const [pattern, resolver] of Object.entries(patterns)) {
      const match = variable.match(new RegExp(pattern));
      if (match) {
        return resolver(match[1]);
      }
    }
    
    return variable; // Return unchanged if no pattern matches
  }
}
```

### Observable Data Flow

```
User Input → FormControl.valueChanges
    ↓
debounceTime(300) // Prevent excessive updates
    ↓
distinctUntilChanged() // Only emit on actual changes
    ↓
Validation Pipeline (sync + async validators)
    ↓
Target Binding Resolution
    ↓
Resource Update (if valid)
    ↓
ResourceService.updateResource()
    ↓
HTTP PUT /api/v2/resources/{id}
    ↓
Success: Update cache + notify user
Failure: Show error + maintain form state
```

**RxJS Operators Used:**
- `shareReplay(1)` - Cache latest emission for new subscribers
- `distinctUntilChanged()` - Filter duplicate emissions
- `debounceTime(ms)` - Delay emissions
- `switchMap()` - Cancel previous requests
- `catchError()` - Error handling
- `takeUntil()` - Subscription cleanup

## Data Binding Implementation

### Binding Syntax and Sources

| Source | Description | Example | Usage |
|--------|-------------|---------|-------|
| `object` | Current resource data | `{Binding Source=object, Path=DisplayName}` | Resource attributes |
| `schema` | Attribute metadata | `{Binding Source=schema, Path=DisplayName.DisplayName}` | Labels, descriptions |
| `rights` | User permissions | `{Binding Source=rights, Path=DisplayName}` | Access control |
| `user` | Current user context | `{Binding Source=user, Path=Department}` | User-specific logic |
| `localization` | Localized values | `{Binding Source=localization, Path=Description}` | Multi-language |

### Binding Resolution Implementation

```typescript
// DetailService.resolveAll() - Main binding resolution method
resolveAll(value: string, dgConf: DialogConfiguration, resourceType: string): Observable<any> {
  // Check for binding syntax
  if (!value || !value.includes('{Binding')) {
    return of(new ValuesObject(value));
  }
  
  // Parse binding
  const regex = /\{Binding Source=(\w+), Path=([^}]+)\}/;
  const match = value.match(regex);
  
  if (match) {
    const source = match[1];
    const path = match[2];
    
    // Resolve based on source
    switch(source) {
      case 'object':
        return this.cacheService.currentResource$.pipe(
          map(resource => this.navigatePath(resource, path)),
          map(val => new ValuesObject(val)),
          distinctUntilChanged()
        );
        
      case 'schema':
        return this.cacheService.getSchema().pipe(
          map(schema => {
            const parts = path.split('.');
            const attribute = schema.attributes[parts[0]];
            return parts[1] ? attribute[parts[1]] : attribute;
          }),
          map(val => new ValuesObject(val)),
          shareReplay(1)
        );
        
      case 'rights':
        return this.cacheService.currentRights$.pipe(
          map(rights => rights[path] || []),
          map(val => new ValuesObject(val))
        );
        
      case 'user':
        return this.cacheService.getCurrentUser().pipe(
          map(user => this.navigatePath(user, path)),
          map(val => new ValuesObject(val)),
          shareReplay(1)
        );
    }
  }
  
  // Handle expressions
  if (value.includes('%EXP_')) {
    return this.resolveExpression(value, dgConf, resourceType);
  }
  
  // Handle environment variables
  if (value.includes('%')) {
    return of(new ValuesObject(this.resolveEnvironmentVariable(value)));
  }
  
  return of(new ValuesObject(value));
}

// Path navigation for nested properties
private navigatePath(obj: any, path: string): any {
  const segments = path.split('/');
  return segments.reduce((current, segment) => {
    return current ? current[segment] : null;
  }, obj);
}
```

### Expression Evaluation Engine

```typescript
// Expression format and parsing
"%EXP_{Binding Source=object, Path=Status} == 'Active'_END%"

// Expression resolution implementation
resolveExpression(expression: string, dgConf: DialogConfiguration): Observable<boolean> {
  // Extract expression content
  const expr = expression.replace('%EXP_', '').replace('_END%', '');
  
  // Find all bindings in expression
  const bindingRegex = /\{Binding[^}]+\}/g;
  const bindings = expr.match(bindingRegex) || [];
  
  // Resolve all bindings to observables
  const bindingObservables = bindings.map(binding => {
    return this.resolveAll(binding, dgConf, resourceType).pipe(
      map(result => ({ 
        binding, 
        value: result.ActualValue 
      }))
    );
  });
  
  // Combine all binding values
  return bindingObservables.length > 0 
    ? combineLatest(bindingObservables).pipe(
        map(resolvedBindings => {
          let evaluableExpr = expr;
          
          // Replace bindings with actual values
          resolvedBindings.forEach(({ binding, value }) => {
            const quotedValue = typeof value === 'string' 
              ? `'${value}'` 
              : JSON.stringify(value);
            evaluableExpr = evaluableExpr.replace(binding, quotedValue);
          });
          
          // Evaluate expression safely
          try {
            // Use Function constructor for safe evaluation
            const result = new Function('return ' + evaluableExpr)();
            return Boolean(result);
          } catch (error) {
            console.error('Expression evaluation failed:', evaluableExpr, error);
            return false;
          }
        }),
        distinctUntilChanged()
      )
    : of(false);
}

// Common expression patterns
const expressionPatterns = {
  // Equality check
  equality: /(.+)\s*==\s*(.+)/,
  // Inequality check  
  inequality: /(.+)\s*!=\s*(.+)/,
  // Null check
  nullCheck: /(.+)\s*!=\s*null/,
  // Boolean AND
  and: /(.+)\s*&&\s*(.+)/,
  // Boolean OR
  or: /(.+)\s*\|\|\s*(.+)/
};
```

## Change Detection and Performance

### OnPush Change Detection Strategy

All components implement `OnPush` strategy for optimal performance:

```typescript
@Component({
  selector: 'app-resource-detail',
  templateUrl: './detail.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush // Prevents unnecessary checks
})
export class ResourceDetailComponent {
  constructor(
    private changeDetector: ChangeDetectorRef,
    private ngZone: NgZone
  ) {}
  
  // Manual change detection when needed
  updateValue(newValue: any) {
    this.value = newValue;
    this.changeDetector.markForCheck(); // Schedule check
  }
  
  // Detach for heavy operations
  performHeavyOperation() {
    this.changeDetector.detach(); // Stop automatic detection
    
    // Perform operation
    this.processLargeDataSet();
    
    this.changeDetector.reattach(); // Resume detection
    this.changeDetector.detectChanges(); // Force immediate check
  }
}
```

### TrackBy Functions for *ngFor

```typescript
// Optimize list rendering with trackBy
trackByControl(index: number, control: DetailControl): string {
  return control.id || index.toString();
}

trackByTab(index: number, tab: DetailTabconfig): string {
  return tab.Name?.ActualValue || index.toString();
}
```

```html
<!-- Template usage -->
<div *ngFor="let control of controls; trackBy: trackByControl">
  <!-- Control rendering -->
</div>
```

### Zone.js Optimization

```typescript
@Injectable({ providedIn: 'root' })
export class PollingService {
  constructor(private ngZone: NgZone) {}
  
  // Run polling outside Angular zone
  startPolling(): Observable<any> {
    return new Observable(observer => {
      let intervalId: any;
      
      this.ngZone.runOutsideAngular(() => {
        // This won't trigger change detection
        intervalId = setInterval(() => {
          // Fetch data
          fetch('/api/status')
            .then(response => response.json())
            .then(data => {
              // Only re-enter zone when emitting
              this.ngZone.run(() => {
                observer.next(data);
              });
            });
        }, 5000);
      });
      
      // Cleanup on unsubscribe
      return () => {
        if (intervalId) {
          clearInterval(intervalId);
        }
      };
    });
  }
  
  // Heavy computation example
  processLargeDataSet(data: any[]): Observable<any[]> {
    return new Observable(observer => {
      this.ngZone.runOutsideAngular(() => {
        // Process without triggering change detection
        const processed = data.map(item => this.complexTransform(item));
        
        // Return to Angular zone for UI update
        this.ngZone.run(() => {
          observer.next(processed);
          observer.complete();
        });
      });
    });
  }
}
```

## Form Validation Pipeline

### Validation Lifecycle

```
FormControl Creation
    ↓
Sync Validators Added
├── Validators.required
├── Validators.pattern(regex)
├── Validators.min/max
└── Custom validators
    ↓
Async Validators Added
├── Uniqueness validation
└── Server-side validation
    ↓
Value Change
    ↓
Sync Validation Run
    ↓
Async Validation Run (if sync passes)
    ↓
Update Validity State
    ↓
Update UI (error messages)
```

### Custom Validators

```typescript
// Uniqueness validator example
uniquenessValidator(xpath: string): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) {
      return of(null);
    }
    
    const query = xpath.replace('%VALUE%', control.value);
    
    return this.resourceService.query(query).pipe(
      map(results => results.length > 0 ? { unique: false } : null),
      catchError(() => of(null))
    );
  };
}
```

## Performance Optimizations

### Observable Management

```typescript
// 1. Share subscriptions
.pipe(shareReplay(1))

// 2. Prevent unnecessary emissions
.pipe(distinctUntilChanged())

// 3. Unsubscribe on destroy
private destroy$ = new Subject<void>();

ngOnInit() {
  this.data$.pipe(
    takeUntil(this.destroy$)
  ).subscribe();
}

ngOnDestroy() {
  this.destroy$.next();
  this.destroy$.complete();
}
```

### Large Form Optimization

```typescript
// Virtual scrolling for many controls
<cdk-virtual-scroll-viewport itemSize="50">
  <div *cdkVirtualFor="let control of controls">
    <control-component [control]="control"></control-component>
  </div>
</cdk-virtual-scroll-viewport>

// Lazy loading of tabs
<mat-tab-group (selectedTabChange)="loadTab($event)">
  <mat-tab *ngFor="let tab of tabs">
    <ng-container *ngIf="tab.loaded">
      <view-tab [controls]="tab.controls"></view-tab>
    </ng-container>
  </mat-tab>
</mat-tab-group>
```

### Memory Management

```typescript
// Clean up subscriptions
private subscriptions = new Subscription();

ngOnInit() {
  this.subscriptions.add(
    this.data$.subscribe()
  );
}

ngOnDestroy() {
  this.subscriptions.unsubscribe();
  
  // Clear cached data
  this.formControl = null;
  this.validationErrors = null;
}
```

## Module Structure

### AppModule (src/app/app.module.ts)

```typescript
@NgModule({
  declarations: [
    AppComponent,
    MsalRedirectComponent
  ],
  imports: [
    BrowserModule,
    BrowserAnimationsModule,
    HttpClientModule,
    RouterModule.forRoot(routes, { 
      useHash: true,
      preloadingStrategy: PreloadAllModules 
    }),
    
    // Material Design modules
    MatToolbarModule,
    MatSidenavModule,
    MatButtonModule,
    MatIconModule,
    MatListModule,
    // ... other Material modules
    
    // Custom modules
    LayoutModule,
    ResourceModule,
    SharedModule,
    
    // MSAL for Azure AD (conditional)
    ...(MYENV.Type === "Cloud" ? [MsalModule] : [])
  ],
  providers: [
    // Core services
    CacheService,
    DetailService,
    ResourceService,
    
    // HTTP interceptors
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },
    
    // MSAL providers (conditional)
    ...(MYENV.Type === "Cloud" ? [
      { provide: MSAL_INSTANCE, useFactory: MSALInstanceFactory },
      { provide: MSAL_GUARD_CONFIG, useFactory: MSALGuardConfigFactory },
      { provide: HTTP_INTERCEPTORS, useClass: MsalInterceptor, multi: true },
      MsalService,
      MsalGuard,
      MsalBroadcastService
    ] : [])
  ],
  bootstrap: [AppComponent, MsalRedirectComponent]
})
export class AppModule {}
```

### Feature Modules

#### LayoutModule (src/app/layout/layout.module.ts)
```typescript
@NgModule({
  declarations: [
    LayoutComponent,
    HeaderComponent,
    SidenavComponent,
    FooterComponent,
    NavigationTreeComponent
  ],
  imports: [
    CommonModule,
    RouterModule,
    MaterialModule,
    SharedModule
  ],
  exports: [LayoutComponent]
})
export class LayoutModule {}
```

#### ResourceModule (src/app/resource/resources.module.ts)
```typescript
@NgModule({
  declarations: [
    // Main components
    ResourceComponent,
    ResourceDetailComponent,
    ResourceWizardComponent,
    ResourceTimelineComponent,
    ViewTabComponent,
    
    // 30+ Control components
    CtrlTextboxComponent,
    CtrlDatetimeComponent,
    CtrlDropdownComponent,
    CtrlIdentitypickerComponent,
    CtrlCheckboxComponent,
    CtrlRadiobuttonlistComponent,
    CtrlNumericboxComponent,
    CtrlListviewComponent,
    CtrlFilterbuilderComponent,
    CtrlProcessdesignerComponent,
    // ... more controls
  ],
  imports: [
    CommonModule,
    FormsModule,
    ReactiveFormsModule,
    MaterialModule,
    SharedModule
  ],
  exports: [ResourceComponent]
})
export class ResourceModule {}
```

#### SharedModule (src/app/shared/shared.module.ts)
```typescript
@NgModule({
  declarations: [
    // Pipes
    SafeHtmlPipe,
    LocalizePipe,
    HighlightPipe,
    
    // Directives
    AutofocusDirective,
    ClickOutsideDirective,
    
    // Common components
    LoadingSpinnerComponent,
    ErrorDisplayComponent,
    ConfirmDialogComponent
  ],
  imports: [
    CommonModule,
    MaterialModule
  ],
  exports: [
    // Export everything for use in other modules
    SafeHtmlPipe,
    LocalizePipe,
    HighlightPipe,
    AutofocusDirective,
    ClickOutsideDirective,
    LoadingSpinnerComponent,
    ErrorDisplayComponent,
    ConfirmDialogComponent
  ]
})
export class SharedModule {}
```

## Routing Architecture

### Route Configuration (src/app/app-routing.module.ts)

```typescript
const routes: Routes = [
  // Error pages (direct access)
  { path: '404', component: NotFoundComponent, canActivate: [DirectAccessGuard] },
  { path: '401', component: UnauthorizedComponent, canActivate: [DirectAccessGuard] },
  { path: '500', component: ServerErrorComponent, canActivate: [DirectAccessGuard] },
  { path: 'maintenance', component: MaintenanceComponent, canActivate: [DirectAccessGuard] },
  
  // Installation wizard (lazy loaded)
  {
    path: 'install',
    loadChildren: () => import('./install/install.module').then(m => m.InstallModule),
    canActivate: [InstallGuard]
  },
  
  // Main application
  {
    path: '',
    component: LayoutComponent,
    canActivate: MYENV.Type === "Cloud" ? [MsalGuard] : [],
    children: [
      // Home pages
      { path: 'home/:id', component: HomeComponent },
      
      // Resource pages (dynamic)
      {
        path: ':sitetype/:id',
        component: ResourceComponent,
        canDeactivate: [CanDeactivateGuard], // Unsaved changes guard
        resolve: { resource: ResourceResolver }
      },
      
      // Admin pages (lazy loaded)
      {
        path: 'admin',
        loadChildren: () => import('./static-pages/static-pages.module')
          .then(m => m.StaticPagesModule),
        canActivate: [AdminGuard]
      },
      
      // Filter builder
      { path: 'filterbuilder', component: FilterBuilderComponent },
      
      // Default redirect
      { path: '', redirectTo: '/home/default', pathMatch: 'full' }
    ]
  },
  
  // Wildcard - must be last
  { path: '**', redirectTo: '/404' }
];

@NgModule({
  imports: [RouterModule.forRoot(routes, {
    useHash: true, // Support for older browsers
    preloadingStrategy: PreloadAllModules, // Preload lazy modules
    enableTracing: false // Set to true for debugging
  })],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

### Route Guards

```typescript
// Unsaved changes guard (src/app/guards/can-deactivate.guard.ts)
@Injectable({ providedIn: 'root' })
export class CanDeactivateGuard implements CanDeactivate<ResourceComponent> {
  canDeactivate(
    component: ResourceComponent,
    currentRoute: ActivatedRouteSnapshot,
    currentState: RouterStateSnapshot,
    nextState?: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean {
    if (component.hasUnsavedChanges()) {
      return this.dialog.open(ConfirmDialogComponent, {
        data: {
          title: 'Unsaved Changes',
          message: 'You have unsaved changes. Do you want to discard them?',
          confirmText: 'Discard',
          cancelText: 'Stay'
        }
      }).afterClosed();
    }
    return true;
  }
}

// Admin access guard
@Injectable({ providedIn: 'root' })
export class AdminGuard implements CanActivate {
  constructor(
    private cacheService: CacheService,
    private router: Router
  ) {}
  
  canActivate(): Observable<boolean> {
    return this.cacheService.getCurrentUser().pipe(
      map(user => {
        const isAdmin = user.memberOf?.includes('Administrators');
        if (!isAdmin) {
          this.router.navigate(['/401']);
        }
        return isAdmin;
      })
    );
  }
}

// Direct access guard (prevents direct URL access)
@Injectable({ providedIn: 'root' })
export class DirectAccessGuard implements CanActivate {
  constructor(private router: Router) {}
  
  canActivate(route: ActivatedRouteSnapshot): boolean {
    // Check if navigation is from within app
    if (this.router.navigated) {
      return true;
    }
    // Redirect to home if direct access
    this.router.navigate(['/']);
    return false;
  }
}
```

## State Management Patterns

### Resource State

```typescript
interface ResourceState {
  resource: Resource;
  permissions: Permission[];
  isDirty: boolean;
  validationErrors: ValidationError[];
}

// Managed via BehaviorSubject
private resourceState$ = new BehaviorSubject<ResourceState>(initialState);
```

### Form State

```typescript
interface FormState {
  values: Map<string, any>;
  validity: Map<string, boolean>;
  touched: Map<string, boolean>;
  errors: Map<string, string[]>;
}
```

## Error Handling

### Global Error Handler

```typescript
@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  handleError(error: Error): void {
    if (error instanceof HttpErrorResponse) {
      // Handle HTTP errors
      this.handleHttpError(error);
    } else if (error instanceof ValidationError) {
      // Handle validation errors
      this.handleValidationError(error);
    } else {
      // Handle unexpected errors
      console.error('Unexpected error:', error);
    }
  }
}
```

### Error Recovery

```typescript
// Retry logic for failed requests
.pipe(
  retryWhen(errors => errors.pipe(
    delay(1000),
    take(3)
  )),
  catchError(error => {
    // Fallback to cached data
    return this.getCachedData();
  })
)
```

## Security Considerations

### XSS Prevention

```typescript
// Sanitize HTML content
constructor(private sanitizer: DomSanitizer) {}

getSafeHtml(html: string): SafeHtml {
  return this.sanitizer.sanitize(SecurityContext.HTML, html);
}
```

### CSRF Protection

```typescript
// Token included in all requests
@Injectable()
export class CsrfInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler) {
    const token = this.getCsrfToken();
    const cloned = req.clone({
      headers: req.headers.set('X-CSRF-Token', token)
    });
    return next.handle(cloned);
  }
}
```

## Debugging Tools

### Development Mode Helpers

```typescript
// Enable debug logging
if (!environment.production) {
  console.log('ViewConfig:', viewConfig);
  console.log('Bindings:', resolvedBindings);
  
  // Add debug information to window
  (window as any).DEBUG = {
    viewConfig,
    cacheService: this.cacheService,
    formState: this.formState
  };
}
```

### Performance Profiling

```typescript
// Measure rendering time
console.time('renderForm');
this.renderForm();
console.timeEnd('renderForm');

// Track Observable subscriptions
let subscriptionCount = 0;
const originalSubscribe = Observable.prototype.subscribe;
Observable.prototype.subscribe = function(...args) {
  subscriptionCount++;
  console.log(`Active subscriptions: ${subscriptionCount}`);
  return originalSubscribe.apply(this, args);
};
```

## Build and Deployment

### Build Configurations (angular.json)

```json
{
  "configurations": {
    "production": {
      "budgets": [
        {
          "type": "initial",
          "maximumWarning": "2mb",
          "maximumError": "5mb"
        }
      ],
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.prod.ts"
        }
      ],
      "outputHashing": "all",
      "optimization": true,
      "sourceMap": false,
      "namedChunks": false,
      "aot": true,
      "extractLicenses": true,
      "vendorChunk": false,
      "buildOptimizer": true
    },
    "development": {
      "buildOptimizer": false,
      "optimization": false,
      "vendorChunk": true,
      "extractLicenses": false,
      "sourceMap": true,
      "namedChunks": true
    },
    "cloudprod": {
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.cloudprod.ts"
        }
      ],
      // Cloud-specific optimizations
      "optimization": true,
      "outputHashing": "all",
      "sourceMap": false
    }
  }
}
```

### Build Commands

```bash
# Development build
ng build --configuration=development

# Production build (on-premise)
ng build --configuration=production

# Cloud production build
ng build --configuration=cloudprod

# Build with bundle analyzer
ng build --configuration=production --stats-json
npx webpack-bundle-analyzer dist/identity-director/stats.json
```

### Bundle Optimization Strategies

#### 1. Lazy Loading Modules
```typescript
// Lazy load feature modules
const routes: Routes = [
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module')
      .then(m => m.AdminModule)
  },
  {
    path: 'install',
    loadChildren: () => import('./install/install.module')
      .then(m => m.InstallModule)
  },
  {
    path: 'process-designer',
    loadChildren: () => import('./process-designer/process-designer.module')
      .then(m => m.ProcessDesignerModule)
  }
];
```

#### 2. Tree Shaking and Dead Code Elimination
```typescript
// Use specific imports for Material modules
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';
// NOT: import * as mat from '@angular/material';

// Use production builds to enable tree shaking
ng build --prod
```

#### 3. Preloading Strategy
```typescript
// Preload all lazy modules after initial load
RouterModule.forRoot(routes, {
  preloadingStrategy: PreloadAllModules
})

// Custom preloading strategy
export class SelectivePreloadingStrategy implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    return route.data && route.data['preload'] ? load() : of(null);
  }
}
```

#### 4. Code Splitting
```typescript
// Dynamic imports for large libraries
async loadProcessDesigner() {
  const { ProcessDesignerComponent } = await import(
    './process-designer/process-designer.component'
  );
  // Use component
}
```

#### 5. Bundle Analysis
```bash
# Generate bundle stats
ng build --prod --stats-json

# Analyze with webpack-bundle-analyzer
npx webpack-bundle-analyzer dist/stats.json
```

## Testing Architecture

### Unit Testing with Jasmine/Karma

```typescript
// Service test (src/app/cache/cache.service.spec.ts)
describe('CacheService', () => {
  let service: CacheService;
  let httpMock: HttpTestingController;
  
  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [CacheService]
    });
    service = TestBed.inject(CacheService);
    httpMock = TestBed.inject(HttpTestingController);
  });
  
  afterEach(() => {
    httpMock.verify();
  });
  
  it('should cache resource requests', () => {
    const mockResource = { ObjectID: '123', DisplayName: 'Test' };
    
    // First call
    service.getResource('123').subscribe(res => {
      expect(res).toEqual(mockResource);
    });
    
    const req = httpMock.expectOne('/api/v2/resources/123');
    req.flush(mockResource);
    
    // Second call should use cache
    service.getResource('123').subscribe(res => {
      expect(res).toEqual(mockResource);
    });
    
    // No second HTTP request
    httpMock.expectNone('/api/v2/resources/123');
  });
});

// Component test (src/app/resource/detail/detail.component.spec.ts)
describe('ResourceDetailComponent', () => {
  let component: ResourceDetailComponent;
  let fixture: ComponentFixture<ResourceDetailComponent>;
  let detailService: jasmine.SpyObj<DetailService>;
  
  beforeEach(() => {
    const spy = jasmine.createSpyObj('DetailService', ['parseDialogConfig']);
    
    TestBed.configureTestingModule({
      declarations: [ResourceDetailComponent],
      imports: [NoopAnimationsModule],
      providers: [
        { provide: DetailService, useValue: spy }
      ],
      schemas: [NO_ERRORS_SCHEMA]
    });
    
    fixture = TestBed.createComponent(ResourceDetailComponent);
    component = fixture.componentInstance;
    detailService = TestBed.inject(DetailService) as jasmine.SpyObj<DetailService>;
  });
  
  it('should parse configuration on init', () => {
    const mockConfig = new ViewConfig();
    detailService.parseDialogConfig.and.returnValue(of(mockConfig));
    
    component.ngOnInit();
    
    expect(detailService.parseDialogConfig).toHaveBeenCalled();
    expect(component.viewConfig).toBe(mockConfig);
  });
});
```

### E2E Testing with Cypress

```typescript
// cypress/integration/resource-edit.spec.ts
describe('Resource Edit Form', () => {
  beforeEach(() => {
    cy.login('admin', 'password');
  });
  
  it('should create new person resource', () => {
    // Navigate to new person form
    cy.visit('/Person/new');
    
    // Fill required fields
    cy.get('[formControlName="FirstName"]').type('John');
    cy.get('[formControlName="LastName"]').type('Doe');
    cy.get('[formControlName="Email"]').type('john.doe@example.com');
    
    // Submit form
    cy.get('button[type="submit"]').click();
    
    // Verify success
    cy.url().should('include', '/Person/');
    cy.get('.success-message').should('contain', 'Resource created successfully');
  });
  
  it('should validate required fields', () => {
    cy.visit('/Person/new');
    
    // Try to submit without filling required fields
    cy.get('button[type="submit"]').click();
    
    // Check for validation errors
    cy.get('.mat-error').should('have.length.greaterThan', 0);
    cy.get('.mat-error').first().should('contain', 'required');
  });
});
```

### Test Coverage

```bash
# Run tests with coverage
ng test --code-coverage

# Coverage report location
open coverage/identity-director/index.html

# Coverage thresholds in karma.conf.js
coverageReporter: {
  check: {
    global: {
      statements: 80,
      branches: 75,
      functions: 80,
      lines: 80
    }
  }
}
```

## Performance Monitoring

### Angular DevTools Integration

```typescript
// Enable debug tools in development
import { enableDebugTools } from '@angular/platform-browser';

platformBrowserDynamic().bootstrapModule(AppModule).then(ref => {
  if (!environment.production) {
    const appRef = ref.injector.get(ApplicationRef);
    const componentRef = appRef.components[0];
    enableDebugTools(componentRef);
  }
});

// Access in browser console
// ng.profiler.timeChangeDetection()
```

### Performance Metrics

```typescript
// Service to track performance
@Injectable({ providedIn: 'root' })
export class PerformanceService {
  measureNavigation(url: string): void {
    const startTime = performance.now();
    
    this.router.events.pipe(
      filter(event => event instanceof NavigationEnd),
      take(1)
    ).subscribe(() => {
      const loadTime = performance.now() - startTime;
      console.log(`Navigation to ${url} took ${loadTime}ms`);
      
      // Send to analytics
      this.analytics.track('navigation', {
        url,
        loadTime,
        timestamp: new Date().toISOString()
      });
    });
  }
  
  measureApiCall(endpoint: string, startTime: number): void {
    const duration = performance.now() - startTime;
    
    if (duration > 1000) {
      console.warn(`Slow API call: ${endpoint} took ${duration}ms`);
    }
  }
}
```

## Security Considerations

### Content Security Policy

```typescript
// Set CSP headers in index.html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline'; 
               style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; 
               font-src 'self' https://fonts.gstatic.com; 
               img-src 'self' data: https:; 
               connect-src 'self' https://login.microsoftonline.com">
```

### XSS Prevention

```typescript
// Sanitize HTML content
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';

@Component({...})
export class SafeContentComponent {
  constructor(private sanitizer: DomSanitizer) {}
  
  getSafeHtml(html: string): SafeHtml {
    return this.sanitizer.sanitize(SecurityContext.HTML, html);
  }
  
  // Trust only when absolutely necessary
  trustHtml(html: string): SafeHtml {
    return this.sanitizer.bypassSecurityTrustHtml(html);
  }
}
```

## Next Steps

- [Dialog Configuration Language](Dialog-Configuration-Language) - XML configuration syntax
- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Advanced Patterns](Advanced-Patterns) - Complex implementation patterns
- [Migration Guide](Migration-From-MIM-Portal) - Upgrading from MIM Portal
- [Quick Start Guide](Quick-Start-Guide) - Build your first form
- [Troubleshooting](Troubleshooting) - Common issues and solutions