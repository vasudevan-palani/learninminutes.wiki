	1. No scripts in index.html, compiler includes them
	2. Templates and styles
	3. Selectors
		a. Attribute selectors []
		b. Class selectors
		c. Pseudo selectors not supported
	4. Data binding
		a. String interpolation
		b. Property binding
		c. Event binding
			i. $event to get all event attribute
			ii. Two way data binding [(ngModel)]
	5. Directives
		a. Structural *ngIf
		b. Attribute directives
	6. Typescript
		a. Public before function arguments will create attributes of the class
		b. Typescript based debugging from chrome
		c. Augury for runtime analysis
	7. @Input decorator
	8. EventEmitter
	9. @Output
	10. Style encapsulation
	11. View encapsulation in component decorator
	12. Local references
	13. ViewChild decorator
	14. ElementRef type
	15. ng-content is like transclude in angular 1
	16. ngOnchanges when @Input has changes
	17. ngOnInit will run after construction
	18. ngDoCheck
	19. ngAfterContentInit after ng-content is 
	20. ngAfterViewInit
	21. ngAfterViewChecked
	22. ngOnDestroy
	23. ngOnChanges called before ngOnInit
	24. @ContentChild to get view references jn ng-content
	
	25. Renderer
	26. @HostListener
	27. @HostBinding
	28. Custom structural directive, * creates ng-template with property binding
	29. Services
	30. Hierarchical injector
	31. Module level providers are Singleton. Component level providers will create one service instance for it and it's all child components only.
	32. @Injectable only if you want to inject any services in the current service.
	33. Routing
		a. Routerlinkoptions exact true
		b. Activated route snapshot params
		c. Can activate, CanActivateChild
		d. Lazy loading
		e. Preloading lazy loading
