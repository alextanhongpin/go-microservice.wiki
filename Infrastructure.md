
Patterns used: `abstract factory`, `builder`, `dependency injection`, `lazy initialization`, `singleton`
```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

type FakeDB struct{}

func NewDB() *FakeDB {
	return new(FakeDB)
}

func (db *FakeDB) Close() error {
	time.Sleep(1 * time.Second)
	fmt.Println("shutting down db")
	return nil
}

// Shutdown represents the shutdown function to coordinate the shutdown.
type Shutdown func(context.Context)

// Supervisor holds the shutdown methods and executes them before the program terminates.
type Supervisor []Shutdown

// Add appends a new shutdown function to the current list of shutdown methods.
func (s *Supervisor) Add(shutdown Shutdown) {
	*s = append(*s, shutdown)
}

// Shutdown loops through each shutdown methods and gracefully shuts them down within the given context.
func (s *Supervisor) Shutdown(ctx context.Context) {
	for _, shutdown := range *s {
		shutdown(ctx)
	}
}

type (
	UserRepository interface {
		Create()
		Read()
		Update()
		Delete()
	}
	UserRepositoryImpl struct {
		db *FakeDB
	}
)

// NewUserRepository creates a new repository with the given database connection.
func NewUserRepository(db *FakeDB) *UserRepositoryImpl {
	return &UserRepositoryImpl{db}
}

func (u *UserRepositoryImpl) Create() {}
func (u *UserRepositoryImpl) Read()   {}
func (u *UserRepositoryImpl) Update() {}
func (u *UserRepositoryImpl) Delete() {}

// UserService depends on UserRepository
type UserService struct {
	repository UserRepository
}

type Container struct {
	// Supervises all the shutdown by looping through all the shutdown methods and executing them.
	onceShutdown sync.Once
	supervisor   Supervisor
	// Required for services that needs to be instantiated once (singleton enablers).
	onceDB sync.Once
	db     *FakeDB
	// If it's a factory (not enabler), we don't need to store a reference to it.
	// userRepository UserRepository
	// userService    *UserService
}

func NewContainer() *Container {
	return &Container{}
}

// Shutdown triggers the shutdown of all the initialized infrastructure.
func (c *Container) Shutdown(ctx context.Context) {
	// Ensure that the services are shutdown only once.
	c.onceShutdown.Do(func() {
		c.supervisor.Shutdown(ctx)
	})
}

// DB is created once (singleton enabler).
func (c *Container) DB() *FakeDB {
	// We only need a single instance of the database for each application, hence a singleton here.
	// If the db is not yet initialised, initialise it first, and add the shutdown method to the
	// supervisor. Note that the infrastructure may have different shutdown function definition,
	// and therefor the adapter pattern is used to match the interface.
	c.onceDB.Do(func() {
		db := NewDB()
		// Adapter pattern, graceful shutdown.
		c.supervisor.Add(func(context.Context) {
			db.Close()
		})
		c.db = db
	})
	return c.db
}

// UserRepository can have multiple instances (factory).
func (c *Container) UserRepository() UserRepository {
	return NewUserRepository(c.DB())
}

// UserService can have multiple instances (factory).
func (c *Container) UserService() *UserService {
	return &UserService{
		repository: c.UserRepository(),
	}
}

func main() {
	// Create the infrastructure container that initializes the dependencies lazily.
	c := NewContainer()
	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		c.Shutdown(ctx)
		fmt.Println("shutting down")
	}()
	userService := c.UserService()
	_ = userService
	// do something with user service.
}
```